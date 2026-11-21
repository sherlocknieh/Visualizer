# 关键词索引

用户说法到代码位置的对照。锚点用函数名、元素 id 或 CSS 类，避免行号漂移。

## 网格坐标画布

| 说法 | 位置 |
| --- | --- |
| 网格 / 细网格 / 整数网格 | [src/svg.html](../../src/svg.html) `.grid-line.minor` / `.grid-line.major` |
| 坐标轴 / 轴线 | [src/svg.html](../../src/svg.html) `#axisLines` |
| 刻度 / 刻度线 | [src/svg.html](../../src/svg.html) `#axisTicks` |
| 刻度文字 / 数值 | [src/svg.html](../../src/svg.html) `#labelLayer`、`render()` |
| 自适应步长 / 网格密度 | [src/svg.html](../../src/svg.html) `niceStep()`、`MINOR_PX`、`LABEL_PX` |
| 缩放 / 滚轮缩放 / 放大缩小 | [src/svg.html](../../src/svg.html) `zoomAt()`、`wheel` 监听、`#zoomIn` / `#zoomOut` |
| 双指捏合 | [src/svg.html](../../src/svg.html) `pointermove` 内 `pinch` 分支 |
| 平移 / 拖拽画布 | [src/svg.html](../../src/svg.html) `pointerdown` / `pointermove` |
| 复位 / 回到 100% | [src/svg.html](../../src/svg.html) `resetView()`、`#zoomReset` |
| 坐标读数 / 鼠标坐标 | [src/svg.html](../../src/svg.html) `.readout`、`#coordX`、`#coordY` |
| 任务卡片 / 全部任务 / 98 个任务 | [src/svg.html](../../src/svg.html) `#card` `.node-title` `.node-subtitle` |
| 拖动卡片 / 移动卡片 | [src/svg.html](../../src/svg.html) `enableDrag()`、`cardPos` |
| 端口 / 白色圆点 / 数字 5 | [src/svg.html](../../src/svg.html) `#port` `.port-dot` `.port-count` |
| 拖动端口 / 移动白点 | [src/svg.html](../../src/svg.html) `enableDrag()`、`portPos` |

## 渐进实现教程

| 说法 | 位置 |
| --- | --- |
| 渐进版本 / 教程 / 分步实现 / step 01a–06 | [src/steps/index.html](../../src/steps/index.html)、[docs/features/svg-steps.md](../features/svg-steps.md) |
| 样式内联 / 元素 style 属性 | [src/steps/](../../src/steps/) 各步骤页元素 `style` 属性 |
| hover 样式 / 悬停 / 媒体查询 / 窄屏样式 / @media | [src/steps/](../../src/steps/) 各页 `<head>` 的 `<style>` |
| A 屏幕空间 / B 世界空间对照 | [src/steps/index.html](../../src/steps/index.html) 各步骤页 |
| 两套写法取舍 | [src/steps/index.html](../../src/steps/index.html) 末尾对比表 |

## viewBox 取景实验

| 说法 | 位置 |
| --- | --- |
| 取景框 / 取景 / viewBox 取景 | [src/viewbox.html](../../src/viewbox.html) `#frame`、`render()` |
| 拖取景框 / 移动框 | [src/viewbox.html](../../src/viewbox.html) `beginDrag()`、`pointermove` |
| 改尺寸 / 四边 / 四角 | [src/viewbox.html](../../src/viewbox.html) `.handle`、`data-dir` |
| 固定世界 / 世界内容 | [src/viewbox.html](../../src/viewbox.html) `#worldContent` |
| 取景裁剪 / 框外裁掉 | [src/viewbox.html](../../src/viewbox.html) `#shotClip`、`#shotClipRect` |
| preserveAspectRatio / meet / slice / none | [src/viewbox.html](../../src/viewbox.html) `#par`、`render()` |
| 留白 / 裁切 / 非等比 | [src/viewbox.html](../../src/viewbox.html) `describeFit()` |
| 比例预设 / 1:1 / 16:9 / 3:2 | [src/viewbox.html](../../src/viewbox.html) `[data-aspect]` |
