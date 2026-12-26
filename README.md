![Paper AI Preflight — Catch AI Writing Errors Before Submission](cover.png)

# Paper AI Preflight · 英文论文交付前纠错审查

[中文](#中文) · [English](#english) · [修改示例 / Before and after](#examples) · [SKILL.md](SKILL.md)

**Can a reader tell what you did, what you found, and what supports the claim?**

## 中文

Paper AI Preflight 是一个用于英文论文投稿或交付前检查的 Codex Skill。它逐句定位读者需要猜测含义的地方，给出英文修改建议，并用你提问的语言解释原因。它只检查文本，不判断作者是否使用了 AI。

### 检查什么

| 检查项 | 审查时要回答的问题 |
| --- | --- |
| 前置修饰语堆叠 | 谁做了什么？时间、范围和来源分别限定哪个动作或对象？ |
| 连字符复合词 | 保留或新增这个词之前，能否在同领域文献中核实相同的含义和搭配？ |
| 抽象形容词 | “高”是和什么相比？“持续”覆盖了哪些观测点？ |
| 疑似自造术语 | 英文文献里是否已有惯用名称？作者提出的新概念是否在首次出现时定义？ |
| 方法段落缺少上下文 | 读者能否从上下文看出研究对象、输入、操作、输出和这一步的目的？ |

### 安装

在 macOS 或 Linux 终端中运行以下命令。需要 Git。若已设置自定义 CODEX_HOME，命令会使用该目录。

```sh
git clone https://github.com/yyss1188/paper-ai-preflight.git "${CODEX_HOME:-$HOME/.codex}/skills/paper-ai-preflight"
```

也可以点击 **Code → Download ZIP**，解压后把含有 SKILL.md 和 agents/ 的文件夹改名为 `paper-ai-preflight`，放进 Codex 的 skills 目录（默认是 `~/.codex/skills/`）。确认 SKILL.md 就在该文件夹内，避免多套一层目录。重新打开 Codex，开始新对话。

### 使用

粘贴英文段落或附上稿件。若已选定目标期刊，请写明刊名。检查 Methods 时，建议附上相邻段落。

> $paper-ai-preflight 请审查附件中的英文论文，按原文顺序列出位置、原句、问题、依据和英文修改稿。请把需要我确认的事项单独列出。

> $paper-ai-preflight 只检查 Methods。请指出哪些步骤的输入、输出或目的不清楚。缺失的信息请直接问我。

核查术语需要可访问的英文文献。可提供论文全文或允许联网检索。Skill 会优先查目标期刊，再查同领域论文，列出支持判断的链接或 DOI。无法检索时会标注“未核实”。检索后未找到稳定用法，也不能据此断定术语是 AI 编造的或概念具有新颖性。

## English

Paper AI Preflight is a Codex skill for reviewing English manuscripts before submission or handoff. It flags passages where readers have to guess what the author means, suggests revisions in English, and explains them in the language of your request. It makes no inference about whether the author used AI.

### What it checks

| Check | Question |
| --- | --- |
| Dense noun phrases | Who did what? Which action or object does each modifier describe? |
| Hyphenated compounds | Before keeping or adding a compound, can we verify that papers in the field use it in the same sense? |
| Abstract adjectives | What comparison supports “high”? Which observations support “sustained”? |
| Unfamiliar terminology | Does the field already have a name for this concept? If the authors introduce a term, do they define it at first use? |
| Missing context in Methods | Can readers identify the subject, input, procedure, output, and purpose of each step from the surrounding text? |

### Installation

Run this command in a macOS or Linux terminal with Git installed. It respects a custom CODEX_HOME.

```sh
git clone https://github.com/yyss1188/paper-ai-preflight.git "${CODEX_HOME:-$HOME/.codex}/skills/paper-ai-preflight"
```

Alternatively, select **Code → Download ZIP**. Extract the archive, rename the folder containing SKILL.md and agents/ to `paper-ai-preflight`, and put it in your Codex skills directory. The default path should be `~/.codex/skills/paper-ai-preflight/SKILL.md`. Reopen Codex and start a new chat.

### Usage

Paste a passage or attach a manuscript. Name the target journal if you have one. Include adjacent paragraphs when reviewing a Methods excerpt.

> $paper-ai-preflight Review the attached manuscript in order. For each issue, give the location, original sentence, explanation, evidence, and suggested revision. List questions for me separately.

> $paper-ai-preflight Check only the Methods section. Flag steps where the input, output, or purpose is unclear. Ask me about missing details.

For terminology checks, supply relevant papers or enable literature searches. The skill checks the target journal first when specified, then the wider field. It provides supporting links or DOIs and flags terms it cannot verify. A search that finds no consistent usage establishes neither AI authorship nor novelty.

## Examples

以下均为虚构示例。改写所用的细节来自各例给定的上下文。若稿件缺少依据，应先向作者确认。

These examples are fictional. Each revision relies on the stated context. If the manuscript lacks that evidence, ask the author first.

### 1. 前置修饰语 · Dense noun phrases

**Before**  
We analyzed nighttime urban monitoring station rainfall measurements.

**After**  
We analyzed the rainfall recorded at night by monitoring stations in urban areas.

夜间限定记录时间，城市限定站点位置。  
The stations are in urban areas. The measurements were taken at night.

### 2. 连字符复合词 · Hyphenated compounds

**Before**  
We reported the batch-averaged loss.

**After**  
For each batch, we reported the mean loss across its samples.

假设公式明确按批次内的样本取平均。若是对多个批次取平均，含义就不同。  
The formula averages losses within each batch. Averaging across batches would describe a different calculation.

### 3. 抽象形容词 · Abstract adjectives

**Before**  
The model maintained high accuracy throughout training.

**After**  
Accuracy was 92%, 93%, and 92% at epochs 5, 10, and 15, respectively.

假设只记录了这三个时间点，也没有给出评价“高”的基准。  
Only three observations were available, with no benchmark for “high.”

### 4. 疑似自造术语 · Unfamiliar terminology

**Before**  
We calculated the prediction harmony index.

**After**  
We calculated the proportion of test cases for which both models predicted the same class.

假设原文公式给出了上述定义，且作者无意引入新指标。  
The equation defines this proportion, and the authors do not intend to introduce a new metric.

### 5. 方法缺少上下文 · Missing context in Methods

**Before**  
We then filtered the data and used the output for comparison.

**After**  
To compare daily rainfall across stations, we excluded days with missing hourly readings at any station. We then summed the hourly readings for each remaining day at each station.

假设相邻段落已说明剔除标准和汇总方式。改写明确了哪些天被剔除，以及如何得到可比较的日降雨量。  
The surrounding paragraphs specify the exclusion rule and calculation. The revision shows which days were retained and how the authors obtained comparable daily totals.
