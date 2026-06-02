# 24 Game Calculator

A single-file HTML5 app that brute-forces all arithmetic expressions equaling 24 from 4 input numbers. Zero dependencies, runs entirely in the browser.

- **TRY 8 8 8 9**

## Features

- **3 operator modes** – Basic (`+ - × ÷`), Power (`^`), Factorial (`!`)
- **Factorial on intermediate results** – e.g. `((7+9)^(1/2))!` finds 24 via `4!`
- **Input factorial** – numbers can be used as themselves or as `n!` (e.g. `9!`, `8!`)
- **20 languages** – full UI translation, switchable at runtime
- **Persistent preference** – language choice saved to `localStorage`

## Usage

1. Open `24_game.html` in any modern browser
2. Enter 4 integers (1–13), separated by spaces or commas
3. Check the desired operator mode(s)
4. Click **Calculate**
5. All unique expressions equaling 24 are listed below

### Examples

| Input | Modes | Will find |
|-------|-------|-----------|
| `1 2 3 4` | Basic | `1 × 2 × 3 × 4`, `(1 + 2 + 3) × 4`, … |
| `7 9 2 1` | Basic + Power + Factorial | `((7 + 9) ^ (1 / 2))!` |
| `8 8 8 9` | Basic + Factorial | `((9! - 8!) / (8! + 8!))!` |

## Modes

| Mode | Operators | Description |
|------|-----------|-------------|
| Basic | `+ - * /` | Standard arithmetic |
| Power | `^` | Exponentiation (as `**` in JS) |
| Factorial | `!` | Applies to input numbers (if `n > 2`) and to any intermediate result whose factorial equals 24 |

An expression is accepted when its value (or its factorial) matches 24 within floating-point tolerance (`1e-9`).

## Language Support

Arabic, Chinese (Simplified), Chinese (Traditional), Dutch, English, French, German, Hindi, Indonesian, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Swedish, Thai, Turkish, Vietnamese.

Select from the dropdown in the top-right corner. The choice is persisted across sessions.

## Algorithm

For each input set (expanded with factorial variants when enabled), the solver enumerates:

- **24 permutations** of 4 numbers
- **64 operator combinations** (`4³`; `5³` when Power is on)
- **5 binary tree structures**

Total up to ~7680 evaluations per input variant. With factorial expansion (up to 16 variants), at most ~120k evaluations—still instant in modern JS engines.



# 24 点计算器

单文件 HTML5 应用，穷举 4 个数字的所有四则运算组合，找出结果为 24 的算式。零依赖，纯浏览器端运行。

## 功能

- **三种运算模式** – 四则运算 (`+ - × ÷`)、幂律 (`^`)、阶乘 (`!`)
- **中间结果阶乘** – 例如 `((7+9)^(1/2))!` 通过 `4!` 得到 24
- **输入数字阶乘** – 每个数字可选以自身或 `n!` 参与计算（如 `9!`、`8!`）
- **20 种语言** – 全界面翻译，运行时可随时切换
- **偏好持久化** – 语言选择存入 `localStorage`

## 用法

1. 用浏览器打开 `24_game.html`
2. 输入 4 个整数（范围 1–13），空格或逗号分隔
3. 勾选所需的运算模式
4. 点击 **计算**
5. 所有结果为 24 的不重复算式会列出

### 示例

| 输入 | 勾选模式 | 会找到 |
|------|---------|--------|
| `1 2 3 4` | 四则运算 | `1 × 2 × 3 × 4`、`(1 + 2 + 3) × 4`…… |
| `7 9 2 1` | 四则运算 + 幂律 + 阶乘 | `((7 + 9) ^ (1 / 2))!` |
| `8 8 8 9` | 四则运算 + 阶乘 | `((9! - 8!) / (8! + 8!))!` |

## 模式说明

| 模式 | 运算符 | 说明 |
|------|--------|------|
| 四则运算 | `+ - * /` | 标准算术运算 |
| 幂律 | `^` | 乘方（JS 中对应 `**`） |
| 阶乘 | `!` | 对输入数字 (`n > 2`) 及中间结果应用阶乘 |

当算式结果（或结果阶乘）与 24 的误差在 `1e-9` 以内即视为匹配。

## 语言支持

阿拉伯语、波兰语、德语、俄语、法语、繁体中文、韩语、荷兰语、葡萄牙语、日语、瑞典语、泰语、土耳其语、西班牙语、意大利语、印地语、印尼语、英语、越南语、简体中文。

右上角下拉菜单切换，选择会跨会话持久保留。

## 算法

对每组输入数字（开启阶乘时会展开变体），求解器枚举：

- **24 种排列** —— 4 个数字的全排列
- **64 种运算符组合**（`4³`；开启幂律时为 `5³`）
- **5 种二叉树结构**

每组变体最多约 7680 次计算。阶乘展开后最多约 120k 次计算，现代 JS 引擎毫秒级完成。



