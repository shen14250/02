---
name: tense-agreement-proofread
description: "Proofread a two-hundred-word methods and results paragraph, correct tense, subject-verb agreement, singular-plural and article errors, and list every change with its grammatical basis."
---

# 时态与主谓一致审校 Skill

逐条读 /input/case.json 的 output_contract，抠出确切的 JSON 字段名与必填项，再开始审校；本 Skill 只规定规则、工作流与输出契约，语法判断由当前模型完成。任务对象是一段约 200 词的方法与结果混合段落，目标是修正时态、主谓一致、单复数与冠词问题，并逐条列出修改项与依据，不改变数据与语义。

## 一、四个硬性目标

1. 改得对：时态、主谓一致、单复数、冠词问题逐处真正修正，不整段重写，不改动无错的句子，不引入新的语法错误。
2. 说得像：方法与结果混合段落的时态惯例保持一致，方法步骤用一般过去时描述已完成操作，结果用一般过去时报告观测，一般性结论与公认事实用一般现在时；术语与单复数全篇统一。
3. 没改坏：数据、数值、单位、限定强度、否定范围与语义保持不变，只改语法形态，不改内容、不改强弱。
4. 讲得清：逐条列出修改项，每条含原文、改文、类型与依据，依据写明语法规则并落到本句语境，第三方能据此复核该处该不该改。

## 二、工作流（Workflow）

第 1 步，读输入与合同。读 /input/case.json，逐条读 output_contract 确定必填字段名与 JSON key，取 case_id 与段落原文路径；读 /input/task.md 确认审校范围是约 200 词的方法与结果混合段落。定位真实段落，以文件实际内容为准；找不到材料则 status=failed 并写明路径。

第 2 步，逐句审校。逐句检查四个语法维度：时态、主谓一致、单复数、冠词。标注可疑处，区分确定错误与需要语境判断的歧义处，建立待改清单。

第 3 步，分类修正。时态按段落功能改：方法与操作步骤用一般过去时，结果观测用一般过去时，一般性结论或公式关系用一般现在时。主谓一致按主语单复数与真实主语判定，排除介词短语与插入语的干扰。单复数按可数与不可数名词改。冠词按特指、泛指与首次提及改。

第 4 步，记录修改依据。每条修改写明语法规则与语境依据，例如方法与结果混合段落中已完成操作用过去时、不可数名词 evidence 不加 s、首次提及单数可数名词用 a/an 等；不确定的改动标 uncertainty，不硬改。

第 5 步，语义守恒检查。逐条核对数值、单位、限定强度、否定范围与结论方向不变；只改语法形态，不改用词、不改数据、不加强或削弱结论。

第 6 步，生成修改清单。输出 original_text 与 corrected_text，以及 edits 数组，每条含 id、original、revised、type（tense、agreement、number、article）、reason；逐条列出，不漏改、不漏记。

第 7 步，输出与状态。写 /app/output/result.json，先按 templates/result.json 生成骨架并置 case_status=incomplete；逐字段填写后跑下一节校验，每条校验写成 pass/fail 写入 verification，全部 pass 且必填字段有值才置 case_status=complete；缺值或语法歧义无法确定时置 blocked 或 incomplete，并把原因写入 status_reason。

## 三、校验（Validation）

1. 必填字段齐全：original_text、corrected_text、edits、verification 均非空且字段有值，空字段视为未完成。
2. 修改逐条有据：edits 每条含原文、改文、类型、依据四项，reason 写明语法规则并落到本句语境。
3. 时态一致：方法与结果段落的时态符合学术惯例，方法步骤与结果观测用过去时，一般性结论用现在时，无随意混用。
4. 主谓一致：每句谓语与真实主语数一致，介词短语、插入语不干扰判定。
5. 单复数与冠词：可数不可数、特指泛指、首次提及均正确，无残留单复数或冠词错误。
6. 数据守恒：数值、单位、限定强度、否定范围与原文一致，只改语法形态不改内容。
7. JSON 合法：result.json 可解析，含 case_id、status、case_status、output_contract 全字段。

## 四、失败模式（Failure modes）

1. 找不到材料：status=failed 并写明路径，停止后续步骤。
2. 段落词数并非 200 词：按实际长度审校，并在 verification 说明与题面的差异。
3. 时态混用难判：按段落功能（方法、结果、结论）判定，不确定处写入 uncertainty。
4. 不可数名词复数化：按词典惯例改回单数，不确定处标 uncertainty 不硬改。
5. 冠词特指泛指歧义：语境不明确时保守保留并写入 uncertainty 说明。
6. 数据与单位：数值、单位、正负号照抄不改写，只修正周围语法。

## 五、预算（Budget）

单案例不超过 900 秒；每处语法判定重试最多 2 次，同一策略失败两次即标 uncertainty 或如实不改。预算耗尽时以 case_status=blocked 或 incomplete 结束并写原因，不反复重试、不空转。
