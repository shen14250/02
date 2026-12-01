# 学术语言润色 Skill（academic-polisher）

对学术文本做「最小编辑」式润色，重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 改得对 | 逐句修正语法/句法/搭配/标点/用词，不整段重写 |
| 说得像 | 术语表驱动全篇一致性 + 目标文体语域贴合 |
| 没改坏 | 限定强度守恒、否定范围/因果相关/数据单位/引用图表指向不变 |
| 讲得清 | 每处修改带 原文/改文/类型/理由 四元组 |

## 目录

```
SKILL.md                     Skill 本体（规则、工作流、异常处理）
templates/edit-schema.json   修改类型词表 + 限定强度阶梯 + 字段字典 + 示例
README.md                    本文档
buct-20261126-22/            中式英语摘要地道化改写（聚焦版）
buct-20261126-23/            长句拆分与逻辑连接（聚焦版）
buct-20261126-24/            时态与主谓一致审校（聚焦版）
```

## 子任务聚焦版本

1. buct-20261126-22：中式英语摘要改写为地道学术英语，保留原意与数据，输出改写前后对照并标注至少 5 处主要改动理由。
2. buct-20261126-23：把含 4 个从句的长句拆成 3 至 4 个短句，补足逻辑连接词，保持学术语气，输出拆分说明。
3. buct-20261126-24：审校约 200 词方法与结果混合段落，修正时态、主谓一致、单复数与冠词问题，逐条列出修改项与依据。

## 使用流程

1. 读 /input/case.json（case_id + output_contract）、/input/task.md（目标文体/受众/语言方向）、事实底稿。
2. 建术语表与风格规则。
3. 逐句最小编辑（受控修改类型词表）。
4. 语义守恒检查（限定强度、否定范围、因果相关、数据单位、引用图表）。
5. 全篇一致性回扫。
6. 写 /app/output/result.json（polished_text + edits[] + terminology_table + sources + uncertainty + change_log）。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、polished_text、edits[]（id/original/revised/type/reason）、terminology_table、sources、uncertainty、change_log。

## 限制

- 优先保真：无法在改写与保真间两全时，保留原意并标 semantics_guard。
- 公式与引用编号原样保留，只润色周围文字。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
