# 可视化实验室（Visualizer）

纯静态前端演示仓库：每页一个自包含 HTML（内联 CSS/JS），无构建、无依赖、无测试。`src/heap.html` 是 SVG 渲染的最大堆可视化，`src/counter.html` 是四位纵向滚轮计数器，`src/svg.html` 是可缩放无限网格坐标画布，`src/steps/` 是它的 8 页渐进实现（6 章，第 1 章拆成 01a–01c；每页 A 屏幕空间 / B 世界空间对照）。

## 文档地图与记忆落点（自动执行，不需要用户提醒）

| 要知道什么 / 发生了什么 | 去哪里 | 判据 |
| --- | --- | --- |
| 新增页面或功能（需求与功能边界） | `docs/features/<页面>.md` | 首次记录时创建；含日期、需求、功能清单与文件 |
| 实现逻辑链路（数据结构、调用顺序、事件流） | `docs/logic/<页面>.md` | 首次记录时创建；一条功能一节，写清上下游 |
| 行为与机制（布局公式、上浮/下沉、动画时序、滚动回卷） | `docs/logic/<页面>.md` | 首次记录时创建；讲清现状逻辑 |
| 用户说法 → 代码位置 | `docs/keyword-index.md` | 首次记录时创建；说法 → 文件:锚点 |
| 架构取舍（技术路线选择、页面拆分） | `docs/decisions/NNNN-<主题>.md` | 首次产生取舍时创建；背景、选项、结论、影响 |
| 已知坑与噪声 | `docs/known-issues.md` | 首次记录时创建；现象、原因、规避方式 |

- 功能与逻辑分开：`features` 只写需求、功能边界与校验，`logic` 写数据结构、功能调用链与事件流。
- 只记现状：行为变化直接改写原条目，不留变更史。
- 代码与文档在同一轮完成，不攒到以后。
- 删除功能就删对应文档，不写没有事实支撑的文档。

## 开工流程

1. **定位**：`src/heap.html` 只有 SVG 一版；计数器在 `src/counter.html`；网格坐标画布在 `src/svg.html`。改动行为时确认是否只有一个页面承载。
2. **核对约定**：页面保持单文件自包含，不引入外部库、构建步骤或跨文件依赖；配色与尺寸沿用文件内 CSS 变量；注释里写出 UI 或 UI 组的通俗名称（如「数字滚轮区」「归零按钮」「节点连线」），方便按需求说法搜索定位。`src/steps/` 的步骤页把样式逐条内联到元素 `style` 属性，变量写在 `<html>` 上；`:hover` 与 `@media` 无法内联，统一写在 `<head>` 的 `<style>` 里，并把会被它们覆盖的基础值（如 `.back` 的 `color`/`border`、`main` 的 `grid-template-columns`、`.zoombar button` 的 `background`/`color`）一并移入，避免内联优先级压住伪类和媒体查询。
3. **实现**：取最小完整集，能改现有页面就不新建文件。
4. **验证**：跑「验证」里的命令，结果如实报告，不跳过失败项。
5. **记录**：按「文档地图与记忆落点」更新文档。
6. **提交**：改动到量就提交，工作区保持干净。

## 验证

| 改动范围 | 命令 |
| --- | --- |
| 内联 JS 语法 | `cd /home/who/Projects/dev-projects/Visualizer && for f in src/*.html src/steps/*.html; do sed -n '/<script>/,/<\/script>/p' "$f" \| sed '1d;$d' > /tmp/check.js && node --check /tmp/check.js && echo "OK: $f"; done; rm -f /tmp/check.js` |
| 视觉与交互 | `cd /home/who/Projects/dev-projects/Visualizer && python3 -m http.server 8000`，浏览器访问 `/src/heap.html`、`/src/counter.html`、`/src/svg.html`、`/src/steps/index.html`（开浏览器前先问用户） |

基线：语法检查本已通过；仓库无单元测试与 lint。

## 维护

页面分工、目录或校验方式变化时同步更新本文件。

## 自动记录

- 每轮改动完成后，询问是否把获得的新信息、新状态写入文档。

## 自动提交

- 仅 git 仓库适用；当前目录不是 git 仓库时跳过提交询问。
- 每轮改动完成后弹窗询问是否提交。
- 提交前确认会话外改动；有则先问用户如何处理（仅本轮 / 一起 / 分批）。
- 仓库有发布脚本时走发布脚本，不先单独 `git commit`。
