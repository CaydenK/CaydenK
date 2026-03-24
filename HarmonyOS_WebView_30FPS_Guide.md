# 鸿蒙 HarmonyOS — 限制 WebView 刷新率到 30 帧

HarmonyOS 的 Web 组件（ArkWeb）本身没有提供一个直接的 `setFrameRate(30)` API。要将 WebView 的刷新率限制到 30fps，需要根据具体场景选择以下方案或组合使用。

---

## 方案一：使用 DisplaySync 控制渲染帧率（推荐）

`DisplaySync` 是 HarmonyOS 提供的显示同步对象，可以精确控制帧回调的触发频率。如果你的 WebView 内容更新是由原生侧驱动的（如通过 `evaluateJavaScript` 定时注入数据），可以用 DisplaySync 来限制驱动频率。

### 核心代码

```typescript
import { displaySync } from '@kit.ArkGraphics2D';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebViewPage {
  controller: webview.WebviewController = new webview.WebviewController();
  private dsync: displaySync.DisplaySync | null = null;

  aboutToAppear(): void {
    this.dsync = displaySync.create();

    const range: ExpectedFrameRateRange = {
      expected: 30,
      min: 0,
      max: 30,
    };
    this.dsync.setExpectedFrameRateRange(range);

    this.dsync.on('frame', (frameTimeNanos: number) => {
      // 每帧回调中驱动 WebView 内容更新
      this.controller.runJavaScript('onNativeFrame()');
    });

    this.dsync.start();
  }

  aboutToDisappear(): void {
    this.dsync?.stop();
    this.dsync = null;
  }

  build() {
    Column() {
      Web({ src: 'https://example.com', controller: this.controller })
        .width('100%')
        .height('100%')
    }
  }
}
```

### 关键参数说明

| 字段       | 含义           | 30fps 设置值 |
| ---------- | -------------- | ------------ |
| `expected` | 期望帧率       | 30           |
| `min`      | 可接受的最低帧率 | 0            |
| `max`      | 可接受的最高帧率 | 30           |

系统会根据 `ExpectedFrameRateRange` 在硬件 VSync 中进行分频，实际回调频率不会超过 `max`。

---

## 方案二：在 WebView 内部通过 JavaScript 节流

如果 WebView 加载的页面是你自己可控的，可以在网页的 JavaScript 层面对 `requestAnimationFrame` 进行节流，将实际绘制频率锁定到 30fps。

### 网页端 JavaScript 代码

```javascript
(function() {
  const TARGET_FPS = 30;
  const FRAME_INTERVAL = 1000 / TARGET_FPS; // ~33.33ms
  let lastFrameTime = 0;

  function throttledRAF(callback) {
    requestAnimationFrame(function(timestamp) {
      const elapsed = timestamp - lastFrameTime;
      if (elapsed >= FRAME_INTERVAL) {
        lastFrameTime = timestamp - (elapsed % FRAME_INTERVAL);
        callback(timestamp);
      } else {
        throttledRAF(callback);
      }
    });
  }

  // 替换全局 requestAnimationFrame
  window.__originalRAF = window.requestAnimationFrame;
  window.requestAnimationFrame = throttledRAF;
})();
```

### 从原生侧注入（ArkTS）

```typescript
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebViewPage {
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .width('100%')
        .height('100%')
        .onPageEnd(() => {
          // 页面加载完成后注入帧率限制脚本
          this.controller.runJavaScript(`
            (function() {
              var TARGET_FPS = 30;
              var FRAME_INTERVAL = 1000 / TARGET_FPS;
              var lastFrameTime = 0;
              var origRAF = window.requestAnimationFrame.bind(window);

              window.requestAnimationFrame = function(callback) {
                return origRAF(function(timestamp) {
                  var elapsed = timestamp - lastFrameTime;
                  if (elapsed >= FRAME_INTERVAL) {
                    lastFrameTime = timestamp - (elapsed % FRAME_INTERVAL);
                    callback(timestamp);
                  } else {
                    origRAF(function(ts) { window.requestAnimationFrame(callback); });
                  }
                });
              };
            })();
          `);
        })
    }
  }
}
```

---

## 方案三：CSS 层面限制动画帧率（简单场景）

对于 CSS 动画驱动的页面，可以在网页中使用 `update` media feature 或手动降低动画步进：

```css
/* 通过 steps() 将动画按帧拆分，配合较长的 duration 模拟低帧率 */
@keyframes slide {
  from { transform: translateX(0); }
  to   { transform: translateX(100px); }
}

.animated-element {
  animation: slide 1s steps(30) infinite;
}
```

也可以通过 JS 设置 CSS 自定义属性来动态控制：

```javascript
document.documentElement.style.setProperty('--fps', '30');
```

---

## 方案四：使用 Web 组件渲染模式 + 节流组合

HarmonyOS Web 组件支持两种渲染模式：

| 模式                       | 说明                                             |
| -------------------------- | ------------------------------------------------ |
| `RenderMode.ASYNC_RENDER`  | 默认。Web 组件作为独立 surface 节点送显，性能更好 |
| `RenderMode.SYNC_RENDER`   | Web 组件与原生组件统一渲染，消耗更多性能资源       |

虽然渲染模式不直接控制帧率，但选择 `SYNC_RENDER` 后，Web 渲染受原生渲染管线调度，配合 `DisplaySync` 可以更精确地控制整体帧率。

```typescript
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebViewPage {
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Web({ src: 'https://example.com', controller: this.controller })
        .width('100%')
        .height('100%')
        .renderMode(RenderMode.SYNC_RENDER)  // 同步渲染模式，受原生管线调度
    }
  }
}
```

> **注意**：`renderMode` 设置后不可动态更改。

---

## 综合推荐方案

对于大多数场景，建议 **方案一 + 方案二** 组合使用：

```typescript
import { displaySync } from '@kit.ArkGraphics2D';
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct LowFPSWebViewPage {
  controller: webview.WebviewController = new webview.WebviewController();
  private dsync: displaySync.DisplaySync | null = null;

  aboutToAppear(): void {
    // 原生侧：通过 DisplaySync 限制驱动频率
    this.dsync = displaySync.create();
    this.dsync.setExpectedFrameRateRange({
      expected: 30,
      min: 0,
      max: 30,
    });
  }

  aboutToDisappear(): void {
    this.dsync?.stop();
    this.dsync = null;
  }

  build() {
    Column() {
      Web({ src: $rawfile('index.html'), controller: this.controller })
        .width('100%')
        .height('100%')
        .onPageEnd(() => {
          // 网页侧：注入 JS 节流 requestAnimationFrame
          this.controller.runJavaScript(`
            (function() {
              var FPS = 30, interval = 1000 / FPS, last = 0;
              var orig = window.requestAnimationFrame.bind(window);
              window.requestAnimationFrame = function(cb) {
                return orig(function(ts) {
                  if (ts - last >= interval) {
                    last = ts - ((ts - last) % interval);
                    cb(ts);
                  } else {
                    orig(function() { window.requestAnimationFrame(cb); });
                  }
                });
              };
            })();
          `);
        })
    }
  }
}
```

这样做的好处是：
1. **原生侧** — DisplaySync 确保原生驱动的更新不超过 30fps
2. **网页侧** — JavaScript 节流确保网页自身的 rAF 动画也被限制到 30fps
3. 两层控制覆盖了所有可能的帧率来源

---

## 注意事项

- `DisplaySync` API 需要 **API 11+**（HarmonyOS 4.0+）。
- `ExpectedFrameRateRange` 是对系统的"建议"，系统会根据实际硬件能力和当前负载进行调度，不保证精确的 30.00fps。
- JavaScript 层面的 rAF 节流只能控制通过 `requestAnimationFrame` 驱动的动画；CSS 动画、视频播放等由浏览器引擎内部驱动，不受此影响。
- 如需对 CSS 动画也生效，可考虑在页面中使用 `will-change: auto` 或降低 CSS 动画的 `animation-duration`。
- 生产环境中建议结合 DevEco Studio 的 **Frame Profiler** 工具验证实际帧率是否符合预期。
