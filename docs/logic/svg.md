# SVG 可缩放网格坐标 · 实现逻辑

## 视图状态与坐标换算

`state = { x, y, k, w, h }`：`x` / `y` 是原点在屏幕上的像素位置，`k` 是缩放倍率，`w` / `h` 是画布尺寸。`world` 图层统一设置 `transform="translate(x y) scale(k)"`，网格、刻度、节点都挂在它下面。

- 屏幕 → 世界：`(px - x) / k`
- 世界 → 屏幕：`wx * k + x`

缩放以某个屏幕点为锚点时，先算出新旧倍率比 `ratio`，再用 `x = px - (px - x) * ratio` 反解平移，保证锚点下的世界坐标不动。

## 渲染流程 `render()`

1. 写入 `world` 的 transform；端口额外 `scale(1/k)`，让圆点在屏幕上保持 20px。
2. 视口四角换算成世界坐标 `left` / `right` / `top` / `bottom`。
3. 取步长：`minor = niceStep(40/k)`，`major = niceStep(160/k)`。
4. 细网格：遍历 `minor` 的整数倍，跳过 0 和与 `major` 重合的线；整数网格独立遍历 `major` 的整数倍（`major` 不必是 `minor` 的整数倍，例如 50 与 20 并存）。
5. 坐标轴：仅当 0 落在可见范围内才绘制对应轴线。
6. 刻度与文字：刻度半长 `5/k`，`labelLayer` 的 `font-size` 设为 `12/k`，文字位置仍用世界坐标，因此缩放时文字大小恒定。按屏幕坐标过滤贴边文字（x 方向 18px、y 方向 12px）；轴线贴顶（`state.y < 16`）或贴左（`state.x < 48`）时跳过对应文字，避免半截字。
7. 更新缩放百分比；若指针仍在画布上，用当前状态刷新左下角读数。

## 自适应步长 `niceStep(min)`

把 `min` 向上取整到 1/2/5 × 10ⁿ。缩放时步长随之换挡（细网格 50 → 20 → 100…），网格密度始终落在可读区间。文字小数位由步长决定：`step < 1` 时按 `ceil(-log10(step))` 保留，`-0` 归一成 `0`。

## 节点卡片与端口拖动

- `cardPos` / `portPos` 是两个独立的世界坐标；`applyNodePositions()` 把它们写进 transform：卡片 `translate(x y)`，端口 `translate(x y) scale(1/k)`，因此端口在屏幕上恒定 20px。
- `render()` 每次都调用 `applyNodePositions()`，缩放或平移后节点位置与倍率同步。
- `enableDrag(element, position)`：`pointerdown` 里 `stopPropagation()` + `preventDefault()` 阻止画布平移，`setPointerCapture()` 让指针移出元素也继续接收事件，并记录抓取偏移 `grab = 指针世界坐标 - position`。
- `pointermove` 时 `position = 指针世界坐标 - grab`；缩放或平移途中拖动也不会跳变。屏幕位移换算成世界位移需除以 `k`（200% 下 100px → 50 单位）。
- `pointerup` / `pointercancel` 移除临时监听与 `dragging` 类；拖动中同步刷新左下角读数。
- 节点不改变 DOM 层级，端口始终绘制在卡片之上。

## 交互事件流

- `wheel`（`passive: false`，阻止页面滚动）：`factor = exp(-deltaY * unit * (ctrlKey ? 0.01 : 0.0012))`，夹到 `[0.25, 4]` 后交给 `zoomAt`。`deltaMode` 为行 / 页时分别乘以 16 / 画布高度。
- `pointerdown` / `pointermove` / `pointerup`：`pointers` Map 记录各指针位置并 `setPointerCapture`。
  - 单指：按指针位移直接平移。
  - 双指：先按中点位移平移，再以中点、两指距离比调用 `zoomAt`。
  - 抬起任一指针时清空捏合基准，全部抬起才移除 `panning` 样式。
- 按钮：`zoomCenter(1.3)` / `zoomCenter(1/1.3)`，百分比按钮调用 `resetView()`。
- 键盘：`+` / `=` 放大，`-` / `_` 缩小，`0` 复位；带 Ctrl / Cmd 时不拦截。
- `resize`：按尺寸差的一半补偿平移，保持视觉中心不动，再重绘。

## 渲染调度

`requestRender()` 用 `requestAnimationFrame` 合并同一帧内的多次重绘请求；拖拽、缩放都只标脏，不直接重画。坐标读数由 `updateReadout()` 直接写 DOM，不进入渲染循环。

## 关键常量

| 常量 | 值 | 作用 |
| --- | --- | --- |
| `MIN_SCALE` / `MAX_SCALE` | 0.05 / 20 | 缩放范围 5%–2000% |
| `MINOR_PX` | 40 | 细网格最小屏幕间距 |
| `LABEL_PX` | 160 | 刻度文字最小屏幕间距 |
| 初始原点 | 42% 宽、55% 高 | `resetView()` 的默认视图 |
| 节点卡片 | 220 × 50，右边缘 x = -12 | 文字内边距 14，圆角 10 |
| 端口 | 半径 10，中心 (0, 0) | 屏幕恒定 20px，内部数字 5 |
