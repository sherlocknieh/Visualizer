# SVG 可缩放画布 · 渐进实现逻辑

## 页面骨架

01a–01c 只有顶部说明 → 左右两个 `.panel` → 每块 SVG 画布 → 底部一句差异说明。从 03 起，面板内再叠加 HTML 浮层（缩放读数与按钮）。

从 02 起，每个页面的 `<script>` 顺序固定：

1. 共用数学：`niceStep`、`isMultiple`、`formatCoord`
2. 共用交互：`enablePan`、`enableZoom`（第 6 步再加 `makeDraggable`、`trackCoords`）
3. A 面板 IIFE：屏幕空间绘制
4. B 面板 IIFE：世界空间绘制

01a / 01b 还没有共用工具，只有两个按面板拆开的 IIFE。

样式逐条写在元素的 `style` 属性上；CSS 变量留在 `<html>` 上供 `var()` 引用。`:hover` 与 `@media` 无法内联，统一放在 `<head>` 的 `<style>` 块里，没有切换内联值的脚本：

- 「悬停样式」：`header .back:hover` 变白、边框变亮；有缩放控件的页面再加 `.zoombar button:hover` 提亮背景与文字。
- 「窄屏样式」：`@media (max-width: 900px)` 把 `main` 改成单列两行排布，并隐藏 `header p`。
- 内联样式优先级高于普通样式表规则，所以会被上述规则覆盖的基础值不写在内联里：`.back` 的 `color`/`border`、`main` 的 `grid-template-columns`、`.zoombar button` 的 `background`/`color` 都放在 `<style>` 中作基础规则。

两套面板各自持有 `view = { x, y, k }`，交互控制器只改这份状态，重绘由面板自己的 `draw()` 完成。

## 每一版新增的链路

### 01a 页面骨架

- `.canvas-wrap`（`position: relative`）是定位基准，`svg.canvas` 用 `position: absolute; inset: 0` 铺满。
- `ResizeObserver` 监听画布，回调里用 `getBoundingClientRect()` 取宽高，写入面板标题的尺寸读数。
- 本步不做绘制，A/B 两个面板结构完全相同。

### 01b 原点

- A：`originX = w * 0.42`、`originY = h * 0.55`，十字线按屏幕像素直接拼 `<path d="M x 0V h M 0 yH w">`。
- B：`<g id="bWorld" transform="translate(x y)">`；十字线只写世界 0，可见范围由 `left = -x`、`right = w - x` 反算。
- 两边都在 `ResizeObserver` 回调里重绘；B 的 `view` 只在首次布局时取一次 42% / 55%。

### 01c 网格线

- A：`view.x/y` 就是屏幕原点；线位 = `origin + i * 50`，直接拼进 `<path d>`。
- B：`transform` 仍只有 `translate`（`scale(1)`）；线位只写世界值 `i * 50`，可见范围由 `left = -x`、`right = w - x` 反算。

### 02 拖拽平移

- `enablePan`：`pointerdown` 记录起点并 `setPointerCapture`；`pointermove` 把位移加到 `view.x/y`；`pointerup` 清理。
- A 重新执行整套屏幕线位计算；B 只更新 `transform`，世界线数据不变。

### 03 滚轮缩放

- `enableZoom`：滚轮因子 `exp(-deltaY * unit * 0.0015)`（触控板捏合用 0.01），夹到 `[0.25, 4]`，倍率夹到 `[0.1, 8]`。
- 锚点缩放：`x' = px - (px - x) * ratio`，保证指针下世界点不动。
- 步长：`minor = niceStep(40 / k)`，`major = niceStep(160 / k)`；细网格跳过与 `major` 重合的线，`major` 线独立成环。
- A：线位 = `view.x + i * minor * k`，1px 线宽无需处理。
- B：线位仍是世界值，`#bGrid path { vector-effect: non-scaling-stroke }` 保持 1px。

### 04 坐标轴与刻度

- A：轴线在 `view.x / view.y`；刻度 ±5px；文字 `font-size: 12px`，标签位置直接用屏幕坐标，贴边过滤比较屏幕像素。
- B：轴线在世界 0；刻度 ±`5/k`；文字层 `font-size: 12/k`，屏幕仍是 12px；贴边过滤用 `view + world * k` 换回屏幕坐标判断。
- 两边都在轴线离开视口时跳过对应刻度；轴线贴顶（`view.y < 16`）或贴左（`view.x < 48`）时跳过对应文字。

### 05 节点与端口

- A：新增 `#aWorld`，只装节点；`drawNodes()` 设置 `translate(view.x, view.y) scale(k)`，卡片再 `translate(CARD.x, CARD.y)`。
- B：卡片、端口直接放进 `#bWorld`；`drawNodes()` 只设置卡片与端口自身的位置。
- 端口统一 `translate(PORT.x, PORT.y) scale(1/k)`：位置在世界坐标，直径在屏幕上恒定 20px。

### 06 拖动与浮层

- `makeDraggable`：`pointerdown` 时 `stopPropagation` 阻止画布平移，记录抓取偏移 `grab = 指针世界坐标 - 节点位置`；移动时 `位置 = 指针世界坐标 - grab`，所以缩放或平移途中拖动不跳变。
- `trackCoords`：`pointermove` 把画布局部坐标换算成世界坐标写入 HUD。
- HUD 与缩放按钮是 HTML 浮层，绝对定位在 `.canvas-wrap` 上，不参与 SVG 坐标变换。
- 复位按钮只重置 `view`，`CARD / PORT` 保留。

## 关键换算

$$\text{screen} = T(x, y)\;S(k)\;\text{world}$$

$$world_x = \frac{px - x}{k},\qquad world_y = \frac{py - y}{k}$$

## 校验记录

- 8 个页面 `node --check` 全部通过。
- 第 6 步 CDP：卡片拖动精确、视图不动；135% 下端口位移按 `1/k` 换算；平移与复位正常；HUD 数值随指针更新；无控制台异常。
- 第 4 步 131%：A/B 同值刻度文字包围盒一致，无裁剪。
