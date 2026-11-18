# 4 位十进制计数器：实现逻辑链路

- 日期：2026-11-19
- 文件：[src/counter.html](../../src/counter.html)
- 功能说明：[docs/features/counter.md](../features/counter.md)

## 数据结构

| 名称 | 作用 |
| --- | --- |
| `value` | 唯一状态，当前计数（0–9999），不保存字符串形式 |
| `tracks` | 4 个 `.track` 元素，窗口 `.reel` 的直接子节点 |
| `positions` | 每位累积格位，即数字带上的当前索引，滚动的真实来源 |
| `shown` | 每位当前显示的数字（0–9），用于判断是否需要滚动 |
| `COPIES` / `BAND_LENGTH` | 数字带份数与总格数（5 份、50 格） |
| `BASE_POS` | 初始格位 20，落在中间那份的 0 上，两侧各留 20 格回卷余量 |
| `SAFE_MIN` / `SAFE_MAX` | 允许滚动的格位区间 10–39，越界时整体平移 ±10 回到带内 |

显示永远是 `value` 的派生结果；`positions` 只决定滚到哪一格，不参与计数。

## 各功能链路

### 1. 初始化：铺出 4 条数字带

`脚本执行 → 循环 DIGITS 次 → createElement('div.reel') → createElement('div.track') 并设 --pos = BASE_POS → 循环 COPIES×10 次生成 .cell 写入 0–9 → reel.appendChild(track) → display.appendChild(reel) → tracks / positions / shown 各推入一份`

- 每条带固定 50 个 `.cell`，`0–9` 重复 5 次，因此向任一方向都能连续滚动 20 格才需要回卷。
- `.reel` 是固定高度的窗口，`.track` 用 `translateY(calc(var(--pos) * var(--cell) * -1))` 上移；`--cell` 与窗口高度同源，滚动一格的位移恰好一格。

### 2. 渲染：value → 补零文本 → 逐位滚动

`render(direction) → String(value).padStart(4, '0') → 逐位取目标数字 → 与 shown 相同则跳过 → roll(i, 目标, direction 或最短路径) → 写回 display 的 aria-label`

- 只有数字真正变化的位才滚动，未变化的位 `.track` 不动。
- 一次步进中任何位的变化都是 `x → x+1`（加一）或 `x → x-1`（减一，9 回绕），所以 `direction` 可以直接当作该位的滚动格数。
- 归零时 `direction = 0`，改走最短路径：前向距离 ≤5 就正滚，否则反向滚 `forward - 10` 格。

### 3. 滚动与回卷

`roll(i, target, step) → next = positions[i] + step → 越界则 positions[i] 平移 ±10 并 place(i, false) 无动画落位 → positions[i] = next → place(i, true) → shown[i] = target`

- `place(i, animate)` 只改 `--pos`；`animate` 为假时临时把 `transition` 设为 `none`，改完强制 `offsetHeight` 重排再恢复，让回卷跳位不产生动画。
- 回卷前后的格位显示同一个数字（相差 10 格），视觉上无缝，滚动方向保持一致。

### 4. 计数与回绕

`step(delta) → value = (value + delta + 10000) % 10000 → render(delta)`
`reset() → value = 0 → render()`

- 先加 `10000` 再取模，抵消 JS 对负数取模仍得负值的行为；9999 加一回到 0000，0000 减一得到 9999。
- 按钮、长按、键盘等所有输入最终都汇到 `step` / `reset`，回绕逻辑只此一处。

### 5. 按钮：单击与长按连击

`bindHold(button, action)` 让同一个按钮同时支持单击与长按：

| 事件 | 动作 | 目的 |
| --- | --- | --- |
| `pointerdown`（仅主键） | 清 `repeated`，`setTimeout(400ms)` 后启动 `setInterval(70ms)`；每次触发置 `repeated = true` 并执行 `action` | 短按不连击，按住后进入连发 |
| `pointerup` | `stop()` 清掉延时与间隔计时器 | 松手立即停止连发 |
| `pointerleave` / `pointercancel` | `stop()` 并清 `repeated` | 指针移出后浏览器不再补 `click`，避免标记残留吞掉下一次点击 |
| `click` | `repeated` 为真则只清标记、不执行；否则执行 `action` | 长按松手时浏览器仍会补一次 `click`，忽略它以免多算一步 |

绑定关系：`#inc → step(1)`、`#dec → step(-1)` 走 `bindHold`；`#reset` 只需单击，直接监听 `click → reset()`。

### 6. 键盘

`window keydown → ArrowUp / ArrowRight → step(1)；ArrowDown / ArrowLeft → step(-1)；r / R → reset；其余按键 return → 命中后 preventDefault()`

- 长按方向键的连续计数交给系统按键重复，不另设计时器。
- `preventDefault` 只对已识别的按键生效，避免方向键滚动页面。

### 7. 视觉与自适应

- 深色面板 `#1d232b` 衬托蓝色数字 `#4db3ff`，`.cell` 的 `text-shadow` 形成辉光。
- `.reel` 用 `mask-image` 做上下 24%–76% 的渐隐，只露出中间一格数字；`linear-gradient` 背景配 `inset` 描边模拟圆柱高光。
- `.reel` 的 `--cell` 为 `clamp(56px, 17vw, 92px)`，数字字号取 0.62 格；4 个窗口 flex 排列，窄屏不溢出。
- 按钮有 `:hover` 提亮、`:active` 缩放、`:focus-visible` 描边；归零按钮用中性灰与加减区分。

### 8. 无障碍

- `#display` 为 `role="status"`，每次 `render()` 更新 `aria-label`（如「当前计数 0042」），屏幕阅读器可读到完整数值。
- 滚动数字由脚本生成且不在无障碍树中暴露单个格位；三个按钮均带 `aria-label` 与 `title`，可 Tab 聚焦并用 Enter / Space 触发。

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
  Value --> Render[render 方向]
  Render --> Roll[逐位 roll 一格]
  Roll --> Positions[(positions)]
  Positions --> Track[.track 的 --pos]
  Render --> Aria[aria-label 读数]
```
