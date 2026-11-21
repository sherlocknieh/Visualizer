# viewBox 取景实验 · 实现逻辑

## 页面结构

- `header` → `main`（宽屏 `1fr 1fr`，窄屏单列两行）→ 两个 `.panel`：A 固定世界、B 取景。
- 隐藏的 `<svg width="0" height="0">` 在 `<defs>` 里放 `#worldContent`，两栏各自 `<use href="#worldContent">`，世界内容只写一遍。
- A 的 `svg#worldSvg`：`viewBox="-1000 -700 2000 1400"` + `preserveAspectRatio="xMidYMid meet"`，是常量，任何交互都不改。
- B 的 `svg#shotSvg`：`viewBox` 与 `preserveAspectRatio` 由脚本写；`<use>` 上挂 `clip-path="url(#shotClip)"`，`clipPath` 与 `#shotClipRect` 定义在同一个 `<svg>` 的 `<defs>` 里。
- 取景框图层 `#frameLayer` 在 A 里、`<use>` 之后：一个 `#frame` 矩形 + 8 个 `.handle` 圆。

## 状态与同步

`box = { x, y, w, h }` 是唯一状态，同时充当 A 的取景框几何和 B 的 `viewBox` 四参数。

`render()` 每次按顺序做：

1. 写 `#frame` 的 `x / y / width / height`。
2. 取 `viewScale = worldSvg.getScreenCTM().a`，把 7px 换算成世界单位，更新 8 个手柄的 `cx / cy / r`。
3. 写 `shotSvg` 的 `viewBox` 与 `preserveAspectRatio`。
4. 写 `#shotClipRect` 的四个属性（与 `viewBox` 同值）。
5. 刷新左栏浮层、右栏 `<code>` 字符串、视口尺寸与适配读数。

## 指针换算

`worldPoint(event)` 用 `createSVGPoint()` + `worldSvg.getScreenCTM().inverse()`。A 面板的 `viewBox` 固定且有 `xMidYMid meet` 留边，走 CTM 反算可以自动吃掉缩放与居中偏移，不必自己算 fit。

## 拖拽与改尺寸

- `pointerdown` 落在 `#frame` 上 → `dir = 'move'`；落在手柄上 → `dir = 手柄的 data-dir`（`nw / n / ne / e / se / s / sw / w`）。
- 记录 `drag = { dir, start: 指针世界坐标, box: 起始状态拷贝 }`，并 `worldSvg.setPointerCapture()`，指针移出画布也继续收到 `pointermove`。
- `pointermove` 分两种：
  - `move`：起始框加上指针位移，再把 `x / y` 夹回世界边界。
  - 改边：固定对边，用绝对坐标重算。拖西边取 `right = start.x + start.w`、`x = clamp(point.x, WORLD.x, right - MIN_W)`、`w = right - x`；东 / 北 / 南同理。
- `pointerup` / `pointercancel` 结束拖拽并释放捕获。

## 边界与最小尺寸

- 宽高下限 `MIN_W = 100`、`MIN_H = 80`；改边时先夹指针位置再反推宽高，因此拖过界不会翻面。
- 移动时 `x ∈ [WORLD.x, WORLD.x + WORLD.w - w]`、`y` 同理，框不会被拖出世界。

## 适配说明 `describeFit(vw, vh)`

读取当前 `preserveAspectRatio`：

- `none`：分别输出横向 `vw / w` 与纵向 `vh / h`。
- `meet`：`s = min(vw / w, vh / h)`；`slice`：`s = max(vw / w, vh / h)`。
- 剩余量 `extraX = vw - w * s`、`extraY = vh - h * s`；取绝对值大的那一边报告，正值是留白、负值是裁切。
- `xMinYMin` 把留白报成右侧 / 下方，其余按居中报成「各多少」。
- 两种情况都接近 0 时输出「正好铺满视口」。

## 比例预设

`[data-aspect]` 按钮以当前中心为目标改宽高：先按当前宽度算高度，超出世界高度就反过来按高度算宽；最后把中心夹回世界内。

## 关键常量

| 常量 | 值 | 作用 |
| --- | --- | --- |
| `WORLD` | -1000 -700 2000 1400 | 世界范围，A 的固定 viewBox |
| `DEFAULT_BOX` | -480 -340 920 640 | 默认取景框 |
| `MIN_W` / `MIN_H` | 100 / 80 | 取景框最小尺寸 |
| `HANDLE_PX` | 7 | 手柄屏幕半径 |
| 世界内容 | 2000 × 1400 | 三级网格 + 圆 / 矩形 / 45° 斜线 / 刻度 |

## 渲染调度

- 交互中每次 `pointermove` 直接调 `render()`；单帧内只有一次，未做 `requestAnimationFrame` 合并。
- `ResizeObserver` 监听两块画布，尺寸变化时重算手柄半径与读数。
- 首次绘制用 `requestAnimationFrame(render)` 等布局稳定后再取 CTM。

## 取舍：viewBox 不裁剪框外内容

`viewBox` 只负责把用户坐标矩形映射到视口，超出矩形的内容仍会画在视口的留边区域里。因此 B 面板额外用 `clip-path` 裁到同一个矩形，才符合「取景器」的直觉；`clipPath` 放在 B 自己 `<svg>` 的 `<defs>` 里，避免跨 SVG 引用。
