---
name: chinglish-abstract-rewrite
description: "Rewrite a Chinglish academic abstract into idiomatic academic English while preserving the original meaning and all data, and output a complete before-after comparison with at least five annotated revision reasons."
---

# 中式英语摘要地道化改写 Skill

逐条读 /input/case.json 的 output_contract，抠出确切的 JSON 字段名与必填项，再开始改写；本 Skill 只规定规则、工作流与输出契约，改写判断由当前模型完成。任务对象是一段中式英语摘要，目标是把直译腔与冗余表达改成地道学术英语，保留原意与全部数据，输出改写前后对照并标注至少 5 处主要改动理由。

## 一、四个硬性目标

1. 改得对：中式英语的典型病灶逐处真正改掉，包括直译腔、冗余名词化、动词弱化为名词、中文思维的固定套话、主语悬空、chinglish 搭配与冠词误用；不是逐字替换，也不是换一种说法掩盖，而是改成地道的学术英语。
2. 说得像：改写后符合英文摘要的语域与人称（第三人称、正式、主动被动得体），术语专业且全篇统一，长短句自然，读起来像母语学者写的摘要，无中文思维痕迹。
3. 没改坏：原意、结论方向、限定强度、否定范围、因果关系、全部数据、数值、单位、引用编号与图表指向保持原样，不在改写中加强或削弱结论，不增删事实信息。
4. 讲得清：输出改写前后的完整对照，至少 5 处主要改动逐条标注原文、改文、修改类型与理由，第三方能据此复核每一处该不该改、为什么改。

## 二、工作流（Workflow）

第 1 步，读输入与合同。读 /input/case.json，逐条读 output_contract 确定必填字段名与 JSON key，取 case_id 与摘要原文路径；读 /input/task.md 确认目标文体为英文学术摘要。定位真实摘要文本，以文件实际内容为准；找不到材料则 status=failed 并写明路径。

第 2 步，诊断中式英语特征。通读全文，逐句标注直译腔、冗余名词化（如 make a decision 应为 decide）、动词弱化为名词、无意义套话（如 with the development of）、主语悬空、代词指代不明、冠词误用、形容词堆叠与句子过长的位置，形成特征清单，作为后置改写与理由依据。

第 3 步，逐句地道化改写。逐句最小改写，只改需要改的地方，不整段重写。名词化还原为动词，套话换成简洁表达，悬空主语补全或改被动，搭配改为地道说法，过长句子按意群适度切分；领域术语、专有名词、化学式、公式与编号原样保留。

第 4 步，语义与数据守恒检查。改写前后逐句核对，确保限定强度（may、could、suggest、indicate 不升级为 show、demonstrate、prove）、否定范围、因果与相关关系、数据数值、单位、正负号、有效数字、引用编号与图表指向不变；无法在改写与保真之间两全时，优先保真并标 semantics_guard 说明。

第 5 步，全篇一致性回扫。改写完成后通读全篇，回扫术语、缩写、大小写、时态、人称与指代是否一致；摘要结论与限定强度不得漂移，同一术语全篇统一写法。

第 6 步，生成对照与改动理由。输出 before_text 与 after_text 完整对照，从全部改动中选出至少 5 处主要改动，每条含 id、original、revised、type、reason；type 用受控词表：register、collocation、syntax、grammar、terminology、semantics_guard。

第 7 步，输出与状态。写 /app/output/result.json，先按 templates/result.json 生成骨架并置 case_status=incomplete；逐字段填写后跑下一节校验，每条校验写成 pass/fail 写入 verification，全部 pass 且必填字段有值才置 case_status=complete；缺值或无法两全时置 blocked 或 incomplete，并把原因写入 status_reason。

## 三、校验（Validation）

1. 必填字段齐全：before_text、after_text、comparison、edits、preservation_check、terminology_table 均非空且字段有值，空字段视为未完成。
2. 改动数量达标：edits 至少 5 处主要改动，每条含原文、改文、类型、理由四项，缺一项即补或标 incomplete。
3. 前后对照完整：comparison 覆盖全部改动，原文与改文逐句对应，没有只改不记、只记不改。
4. 数据守恒：数值、单位、正负号、限定强度、引用编号与图表指向与原文一致，preservation_check 逐项 pass。
5. 地道性达标：无直译腔、无冗余名词化、无 chinglish 搭配残留，术语全篇统一，语域符合英文学术摘要。
6. 保真优先：无法两全的改动标 semantics_guard 并写明为何保留原表达。
7. JSON 合法：result.json 可解析，含 case_id、status、case_status、output_contract 全字段。

## 四、失败模式（Failure modes）

1. 找不到材料：status=failed 并写明路径，停止后续步骤。
2. 摘要含引用与数据：引用编号、数值、单位、正负号照抄不改写，只润色周围文字。
3. 术语表内部冲突：以首次出现为准，冲突写入 uncertainty 并说明。
4. 无法在改写与保真之间两全：保留原意与限定强度，改动标 semantics_guard。
5. 原文含乱码或非英语片段：标 [[乱码]] 并保留原字节，不硬改，写入 uncertainty。
6. 摘要过短或不成段：按原文长度诚实改写，不扩写事实、不补充内容，并在 uncertainty 说明。

## 五、预算（Budget）

单案例不超过 900 秒；每句改写重试最多 2 次，同一策略失败两次即换等价表达或如实标 uncertainty。预算耗尽时以 case_status=blocked 或 incomplete 结束并写原因，不反复重试、不空转。
