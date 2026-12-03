# AI PM Coach · 接入真实题库

[返回案例档案](ai-pm-coach-entry.md) · [打开本地笔记本](../index.html)

本节位于「答题 → 测评结果」。在上一课的模拟页基础上，换用整理后的题库和本次作答计算维度分数。诊断文字仍用模拟内容。

| 步骤 | 课程规格 |
| --- | --- |
| 设计数据模型 | 基础字段包含唯一 ID、题型（单选、多选、情景、简答）、题干、选项（选择题）、正确答案、参考答案（情景题）。标注字段包含六个维度之一、考察点、难度 1–5、解析和关键词。上线后再积累总作答次数、正确率、被标记问题次数 |
| 清洗 | 把原始题库整理成结构清晰的 Markdown，每题分开「问题」和「参考答案」。按文件格式和长度选择上下文能力合适的模型 |
| 构造标注流程 | 课件用约 300 道 Markdown 题演示。向 LLM 提供一条样例，请它起草批量改写及标注的提示词，明确输出结构 |
| 数据标注 | 改成选择题，归类并提取考察点、难度、关键词，给出正确答案及解析。课件示例单列原题、类别、考察点、难点、关键词、改写题、正确答案与解析 |
| 接入真实题库 | 从课件所述 `structured_pm_interview_question_bank.md` 随机抽 15 题，显示题干、选项与维度。答完后按维度计算正确率，用「正确率 × 100」得到雷达图分数。诊断暂用模拟文案 |
| 持久化 | 用 `localStorage` 保存题号、用户答案、是否正确与用时，刷新后保留答题历史 |

**补充验收**　先用小批样题检查题目归类、答案和解析，再测试抽题无重复、人工复算维度分数、刷新后历史可读。六维抽题覆盖、跳题的计分口径、无作答维度的呈现及总分汇总规则待确认。

**原图索引**　[旅程](assets/ai-pm-question-bank/01.png) · [MVP](assets/ai-pm-question-bank/02.png) · [课题](assets/ai-pm-question-bank/03.png) · [流程](assets/ai-pm-question-bank/04.png) · [基础字段](assets/ai-pm-question-bank/05.png) · [清洗](assets/ai-pm-question-bank/06.png) · [动态字段](assets/ai-pm-question-bank/07.png) · [标注字段](assets/ai-pm-question-bank/08.png) · [转换目标](assets/ai-pm-question-bank/09.png) · [模型选择](assets/ai-pm-question-bank/10.png) · [标注字段回顾](assets/ai-pm-question-bank/11.png) · [标注目标](assets/ai-pm-question-bank/12.png) · [提示词](assets/ai-pm-question-bank/13.png) · [输出样例](assets/ai-pm-question-bank/14.png) · [真实数据接入](assets/ai-pm-question-bank/15.png)
