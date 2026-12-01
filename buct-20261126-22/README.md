# 中式英语摘要地道化改写 Skill

把一段中式英语摘要改写成地道学术英语，保留原意与全部数据，输出改写前后完整对照，并标注至少 5 处主要改动的理由。

## 处理目标

1. 改得对：直译腔、冗余名词化、动词弱化为名词、chinglish 搭配、主语悬空等中式英语病灶逐处真改掉。
2. 说得像：改写后符合英文学术摘要的语域、人称与术语规范，长短句自然，无中文思维痕迹。
3. 没改坏：原意、结论方向、限定强度、数据、数值、单位、引用编号与图表指向保持原样。
4. 讲得清：输出改写前后对照，至少 5 处主要改动逐条标原文、改文、类型、理由。

## 目录

```
SKILL.md                   技能本体：目标、工作流、校验、失败模式、预算
templates/result.json      结果模板：before/after、comparison、edits、preservation_check 等
README.md                  本文档
```

## 输入输出

- 输入：/input/case.json（case_id + output_contract）、/input/task.md、中式英语摘要原文。
- 输出：/app/output/result.json，必含 case_id、status、case_status、output_contract 全部字段。

## 改动类型词表

- register：直译腔、冗余名词化、人称误用、口语化、宣传化、绝对化。
- collocation：搭配不当、用词错误。
- syntax：悬垂修饰、长句切分、语序、平行结构。
- grammar：主谓一致、时态、语态、冠词、介词、单复数。
- terminology：术语统一、缩写形式、大小写连字符。
- semantics_guard：为守住原意而做的保守保留。

## 限制

- 优先保真：无法在改写与保真之间两全时，保留原意与限定强度，并标 semantics_guard。
- 引用编号、公式、数据与单位原样保留，只润色周围文字。
- 正式案例输入与测评分由平台提供，本仓库不预置任何正式案例答案。
