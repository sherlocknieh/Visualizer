# 4 位十进制计数器

- 日期：2026-11-19
- 文件：[src/counter.html](../../src/counter.html)

## 需求

单页展示一个 4 位十进制计数器：七段数码管显示 0000–9999，支持加减与归零，越界回绕。

## 数据结构

| 名称 | 作用 |
| --- | --- |
| `value` | 唯一状态，当前计数（0–9999），不保存字符串形式 |
| `DIGIT_SEGMENTS` | 数字字符 → 亮段字母串，如 `'2' → 'abdeg'` |
| `SEGMENT_SHAPES` | 段字母 → SVG `polygon` 顶点，坐标基于 54×92 视口 |
| `segmentsByDigit` | 4 组 `{ a–g: polygon }`，下标 0 为千位、3 为个位 |

显示永远是 `value` 的派生结果，不存在第二份计数状态。

## 各功能链路

### 1. 初始化：把段形状装配成 4 根管

`脚本执行 → 循环 DIGITS 次 → createElementNS('svg') → 循环 a–g 建 polygon 并写入 SEGMENT_SHAPES[段名] → 按段名收进 segments → display.appendChild(svg) → segmentsByDigit.push(segments) → render()`

- 每根管固定 7 个 `polygon`，顺序 a–g；`segmentsByDigit` 只存引用，渲染时不再查询 DOM。
- SVG 标记 `aria-hidden="true"`，读数统一交给外层 `#display` 播报。

### 2. 渲染：value → 补零文本 → 段开关

`render() → String(value).padStart(4, '0') → split('') → 逐位查 DIGIT_SEGMENTS[字符] → 遍历该管 7 段执行 classList.toggle('on', 亮段串.includes(段名)) → 写回 display 的 aria-label`

- 只切 class，不重建 DOM；`.seg` 默认暗色，`.seg.on` 变亮并加辉光，CSS 的 `fill` / `filter` 过渡负责淡入淡出。
- 四位数统一补零，`7` 显示为 `0007`；前导零不做变暗处理。

### 3. 计数与回绕

`step(delta) → value = (value + delta + 10000) % 10000 → render()`
`reset() → value = 0 → render()`

- 先加 `10000` 再取模，抵消 JS 对负数取模仍得负值的行为；9999 加一回到 0000，0000 减一得到 9999。
- 按钮、长按、键盘等所有输入最终都汇到 `step` / `reset`，回绕逻辑只此一处。

### 4. 按钮：单击与长按连击

`bindHold(button, action)` 让同一个按钮同时支持单击与长按：

| 事件 | 动作 | 目的 |
| --- | --- | --- |
| `pointerdown`（仅主键） | 清 `repeated`，`setTimeout(400ms)` 后启动 `setInterval(70ms)`；每次触发置 `repeated = true` 并执行 `action` | 短按不连击，按住后进入连发 |
| `pointerup` | `stop()` 清掉延时与间隔计时器 | 松手立即停止连发 |
| `pointerleave` / `pointercancel` | `stop()` 并清 `repeated` | 指针移出后浏览器不再补 `click`，避免标记残留吞掉下一次点击 |
| `click` | `repeated` 为真则只清标记、不执行；否则执行 `action` | 长按松手时浏览器仍会补一次 `click`，忽略它以免多算一步 |

绑定关系：`#inc → step(1)`、`#dec → step(-1)` 走 `bindHold`；`#reset` 只需单击，直接监听 `click → reset()`。

### 5. 键盘

`window keydown → ArrowUp / ArrowRight → step(1)；ArrowDown / ArrowLeft → step(-1)；r / R → reset；其余按键 return → 命中后 preventDefault()`

- 长按方向键的连续计数交给系统按键重复，不另设计时器。
- `preventDefault` 只对已识别的按键生效，避免方向键滚动页面。

### 6. 视觉与自适应

- 深色面板 `#1d232b` 衬托亮段 `#4db3ff`、暗段 `#2b333d`；`.seg.on` 的 `drop-shadow` 形成辉光。
- `.digit` 宽 `clamp(44px, 15vw, 88px)`，`aspect-ratio: 54 / 92` 保持管形；4 根管以 flex 排列，窄屏不溢出。
- 按钮有 `:hover` 提亮、`:active` 缩放、`:focus-visible` 描边；归零按钮用中性灰与加减区分。

### 7. 无障碍

- `#display` 为 `role="status"`，每次 `render()` 更新 `aria-label`（如「当前计数 0042」），屏幕阅读器可读到完整数值。
- 7 段全部 `aria-hidden`，避免逐段朗读；三个按钮均带 `aria-label` 与 `title`，可 Tab 聚焦并用 Enter / Space 触发。

## 输入到显示的完整链路

```mermaid
flowchart LR
  Inc[+ 按钮 / ↑ →] --> Step[step 1]
  Dec[− 按钮 / ↓ ←] --> StepNeg[step -1]
  Hold[长按计时器 每 70ms] --> Step
  Hold --> StepNeg
  Step --> Value[(value)]
  StepNeg --> Value
  Reset[↺ 按钮 / R] --> Zero[reset]
  Zero --> Value
  Value --> Render[render]
  Render --> Segs[4×7 段 class 切换]
  Render --> Aria[aria-label 读数]
```

## 校验

内联脚本通过 `node --check`；用 DOM 桩模拟点击与键盘，覆盖初始 0000、加一、减一、双向回绕、归零与长按连击。
