---
name: long-sentence-split
description: "Split a long sentence containing four clauses into three or four short sentences, add logical connectives where needed, keep the academic register, and output a complete splitting explanation."
---

# 长句拆分与逻辑连接 Skill

逐条读 /input/case.json 的 output_contract，抠出确切的 JSON 字段名与必填项，再开始拆分；本 Skill 只规定规则、工作流与输出契约，拆分判断由当前模型完成。任务对象是一句含 4 个从句的长句，目标是把 4 个从句拆成 3 至 4 个短句，按逻辑关系补足连接词，保持学术语气，输出完整拆分说明，不改变原意。

## 一、四个硬性目标

1. 改得对：准确识别长句中的主句与 4 个从句，把从句边界、引导词与谓语数理清，拆成 3 至 4 个短句，每个短句语法自足、主谓完整、可独立成句。
2. 说得像：按句间真实逻辑关系补足连接词（因果、转折、递进、并列、让步、条件），保持学术语域，不用口语连词，不堆砌连接词，句式衔接自然。
3. 没改坏：拆分前后语义等价，主谓、指代、限定强度、否定范围、因果关系与数据全部保持不变，不因拆分改变信息的强弱与指向。
4. 讲得清：输出完整拆分说明，逐条标注每个短句来源自哪个从句、在哪一拆点断开、补了哪个连接词及理由，第三方能据此复核拆分是否等价。

## 二、工作流（Workflow）

第 1 步，读输入与合同。读 /input/case.json，逐条读 output_contract 确定必填字段名与 JSON key，取 case_id 与长句原文路径；读 /input/task.md 确认任务为长句拆分。定位真实长句，以文件实际内容为准；找不到材料则 status=failed 并写明路径。

第 2 步，从句切分。找出主句与 4 个从句，标注每从句的类型（定语、状语、宾语、同位语、主语从句等）、引导词（that、which、when、because、although 等）与谓语位置，形成 clause_analysis；引导词缺失或从句边界模糊处如实标注，不臆造。

第 3 步，确定拆分方案。把 4 个从句重组为 3 至 4 个短句，每个短句承载一个核心命题，主干先行或按原文逻辑顺序推进；拆点选在从句边界，不把一个完整意群硬拆开，不改变从属关系。

第 4 步，补足逻辑连接词。按相邻短句间的真实关系补 therefore、however、moreover、in contrast、whereas、in addition、for example 等学术连接词，或改为主从连词与过渡语；关系不明确的用并列连接并说明，不臆造因果或转折。

第 5 步，语义守恒检查。逐句核对拆分前后主谓是否一致、指代是否明确、限定强度（may、could、suggest 等）与否定范围是否不变、数据与因果是否不漂移；指代模糊处补先行词或用名词复指，改动写入说明。

第 6 步，生成拆分说明。输出 original_sentence、clause_analysis、split_sentences、connectives_added 与 explanation；explanation 逐条写清每个短句的来源从句、拆点位置、补的连接词与理由，拆分前后信息一一对应。

第 7 步，输出与状态。写 /app/output/result.json，先按 templates/result.json 生成骨架并置 case_status=incomplete；逐字段填写后跑下一节校验，每条校验写成 pass/fail 写入 verification，全部 pass 且必填字段有值才置 case_status=complete；缺值或逻辑关系无法确定时置 blocked 或 incomplete，并把原因写入 status_reason。

## 三、校验（Validation）

1. 必填字段齐全：original_sentence、clause_analysis、split_sentences、connectives_added、explanation 均非空且字段有值，空字段视为未完成。
2. 数量达标：长句含 4 个从句，clause_analysis 列全；拆分结果为 3 至 4 个短句，多拆少拆即标 incomplete 并写 reason。
3. 逻辑连接到位：每处句间关系有对应连接词，或写明省略连接词的理由，无逻辑断层、无错误因果或转折。
4. 学术语气：连接词与句式符合学术语域，无口语连词、无祈使或宣传化表达。
5. 语义等价：拆分前后主谓、指代、限定强度、否定范围、数据与因果关系逐项一致，无信息增删。
6. 说明完整：explanation 逐条标注来源从句、拆点、补词与理由，与 split_sentences 一一对应。
7. JSON 合法：result.json 可解析，含 case_id、status、case_status、output_contract 全字段。

## 四、失败模式（Failure modes）

1. 找不到材料：status=failed 并写明路径，停止后续步骤。
2. 从句边界模糊：按引导词与谓语数量判定，仍无法确定处写入 uncertainty，不硬拆。
3. 拆分后指代不明：补先行词或用名词复指，不改变原意。
4. 逻辑关系隐含或不明：不臆造因果转折，关系不明时用并列连接并写入 uncertainty。
5. 连接词重复：避免同一连接词连续出现，换等价表达或调整句式。
6. 长句从句数并非 4 个：按实际从句数拆分，并在 explanation 说明与题面的差异。

## 五、预算（Budget）

单案例不超过 900 秒；每个拆分方案重试最多 2 次，同一策略失败两次即换拆分点或如实标 uncertainty。预算耗尽时以 case_status=blocked 或 incomplete 结束并写原因，不反复重试、不空转。
