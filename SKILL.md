---
name: academic-polisher
description: "Polish academic writing with sentence-level minimal edits while preserving meaning, qualifier strength, data, units and citations. Enforce whole-document terminology consistency, match the target register, and log every change with original, revised, type and reason."
---

# 学术语言润色 Skill

对一段学术文本做「最小编辑」式润色：改掉真正的错误，贴合目标文体，守住原意与限定强度，并给每一处修改留下可复核的记录。本 Skill 只规定规则与方法，改写本身由模型完成。

## 四个硬性目标

1. 改得对：语法、句法、搭配、标点、用词错误被真正改掉，不是换一种说法掩盖。
2. 说得像：改写后符合目标文体与语域，术语全篇统一，读起来仍像同行写的学术文本。
3. 没改坏：原意、限定强度、数据、单位、引用编号、图表指向保持不变，不在润色中偷偷加强或削弱结论。
4. 讲得清：每一处修改都有原文、改文、修改类型与理由，第三方能据此判断这处该不该改。

## 执行闭环（必须完成）

1. 先盘点 /input 下事实底稿与目标约束，逐字读取本案例 output_contract；目标语言、文体、篇幅、是否允许重写及输出字段以案例为最高优先级。把未经修改的原文保存为 /app/work/original.txt，禁止边读边改导致失去基线。
2. 先交付润色后的完整文本，再填写逐句修改记录；不能只给修改建议或抽样几句。每处修改的 original 必须是原文连续片段，revised 必须与其一一对应，未改文字保持逐字不变。
3. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind polish --case /input/case.json --result /app/output/result.json --original /app/work/original.txt --report /app/work/audit.json。它检查数字、引用、图表标签及修改记录对齐；errors 必须修复并重跑，warnings 逐项回看原文。
4. 从 original 与 edits 重建 polished_text，确认所有应改处已落入最终文本、最终文本中的每处变化都有记录；审计不能判断语言质量，仍须通读全篇检查语法、逻辑连接、语域和术语一致性。
5. 模板占位符与示例不得进入正式结果。原文本身存在事实或逻辑问题时只标注、不借润色改事实；只能部分完成时 status=partial 并说明未处理范围。

## 执行步骤

### 第 1 步 读输入与约束

读 /input/case.json，取 case_id、任务要求、output_contract 字段、材料路径。读 /input/task.md 确认目标文体（期刊论文、学位论文、基金申请书、审稿回复、英文摘要）、受众、语言方向（中译英、英译中、同语言润色）与格式约束。读事实底稿；找不到材料标 status=failed。

### 第 2 步 建术语表与风格规则

从底稿和任务要求中抽取领域术语、缩写、大小写与连字符约定，建成术语表（每项：原文、锁定写法、首次出现位置、备注）。规则：缩写首次出现给全称加缩写；同一概念全篇统一写法；数字单位、化学式、专有名词不改写。抽取目标文体要求：语域（正式程度）、人称（第三人称/主动被动）、时态惯例。

### 第 3 步 逐句最小编辑

逐句处理，只改需要改的地方，不整段重写。修改类型（受控词表）：

- grammar：主谓一致、时态、语态、冠词、介词、单复数。
- syntax：悬垂修饰、长句切分、语序、平行结构。
- collocation：搭配不当、用词错误。
- punctuation：标点、括号、连字符、破折号。
- terminology：术语统一、缩写形式、大小写连字符。
- register：口语化、宣传化、绝对化、人称误用、直译腔、冗余名词化。
- semantics_guard：为守住原意而做的保守保留（见第 4 步）。

### 第 4 步 语义守恒检查（没改坏）

润色前后逐句核对，确保不改变以下内容：

- 限定强度：不把 may、could、suggest、indicate 升级为 show、demonstrate、prove，也不反向降级。
- 否定范围：not、no、only、unless、except 的否定范围不变。
- 因果与相关：because、since、due to（因果）与 associated with、correlated with（相关）不互换。
- 数据与单位：数值、单位、正负号、上下标、有效数字照抄。
- 引用与图表指向：[12]、Fig. 2、Table 1、Eq. (3) 照抄，不重排不换号。
- 条件与量词：if、when、under、all、some、most 的范围不变。

若无法在改写与保真之间两全，优先保真，并在修改记录里标 semantics_guard 说明。

### 第 5 步 全篇一致性回扫

改写完成后通读全篇，回扫术语、缩写、大小写、时态与指代是否一致；同一段重复润色时结论与限定强度不得漂移。

### 第 6 步 输出

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status（success 或 partial 或 failed 及原因）。
- output_contract：把 /input/case.json 的 output_contract 中每个字段原样复制并填写。
- polished_text：润色后的完整文本（可编辑）。
- edits：逐句修改记录数组，每项含 id、original、revised、type、reason。
- terminology_table：术语表。
- sources：底稿实际路径。
- uncertainty：材料不足、术语冲突、目标文体不明、需人工确认等。
- change_log：改动记录。

可选再输出逐段对照（原文段落与改后段落并排），便于复核。

## 自检清单

润色完逐项核对：语法句法搭配标点用词错误是否真改掉；术语缩写大小写连字符是否全篇统一；文体语域是否符合目标；限定强度、否定范围、因果相关、数据单位、引用图表指向是否原样；每处修改是否都有原文改文类型理由；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

超长输入：分章节处理，先保存部分结果再继续。编码混乱：标 [[乱码]] 并保留原字节，不硬改。公式与引用混杂：公式与引用编号原样保留，只润色周围文字。中英日混排：只润色目标语言部分，其余原样保留并标注。术语表内部冲突：以首次出现为准，冲突在 uncertainty 列出。目标文体不明：按通用学术规范处理并在 uncertainty 标注。纯内容问答：不触发改写，只回答问题。

## 资源

templates/edit-schema.json（修改类型与字段字典）、scripts/audit.py（修改记录与保护 token 审计）、README.md。核心润色按本文规则完成。
