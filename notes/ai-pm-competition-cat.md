# AI PM Coach · 竞品分析与简化 CAT

[返回案例](ai-pm-coach-entry.md) · [上一节：真实题库](ai-pm-question-bank.md) · [本地笔记本](../index.html)

## 竞品观察与差异化

课程建议在基础流程跑通后观察竞品的取舍，理解设计原因，再判断哪些做法适合本案例的用户。「品味」在课件中强调贴近实际用户。以下记录课程和用户补充观察。

| 对象 | 观察 | 对案例的启发 |
| --- | --- | --- |
| 牛客网大厂真题题库 | 真题与答案以信息价值为主。推荐顺序可能未按最新排列，待核实 | 交代题目来源与时效，从答题延伸到短板诊断和针对性练习 |
| 人人都是产品经理 | 文章与解析依赖 UGC，支持自主学习 | 从阅读的知识点衔接到可作答与可评估的练习 |
| Product Management Exercises | 全球大厂开放题、严格的题目与训练分类、社区拟答及官方反馈。课程认为深度练习对临近面试的用户可能偏慢 | 借鉴分类和解析，用更短的流程定位优先补的知识点 |

差异化假设是把「测评 → 诊断 → 定向练习」连起来。固定 15 题可能让高水平用户花时间回答过易的题，也可能让初学者连续答错，难以进一步区分水平。课程提出简化自适应测评作为候选方向。

## 课件中的简化 CAT

每个维度初始难度为 3。轮询未做满 3 题的维度，再在对应难度档随机抽题。答对该维度难度上调 1（最高 5），答错下调 1（最低 1）。新分数 = 旧分数 × 0.7 + 本题贡献 × 0.3。

| 难度 | 答对贡献 | 答错贡献 |
| --- | --- | --- |
| 低（1–2） | 50–60 | 20–30 |
| 中（3） | 70–80 | 40–50 |
| 高（4–5） | 90–100 | 50–60 |

课程用简化规则降低工程成本，通过题量上限控制耐心消耗，难题答错的贡献区间设计用于鼓励探索。LLM 可协助起草逻辑，规则由人确认、代码执行，并记录每题的抽题决策和分数变化。

**补充分析**　课件同时要求六维每维至少 3 题、最多 15 题，最低覆盖实际上需要 18 题。可比较「最多 15 题、每维至少 2 题」与「每维至少 3 题、上限至少 18 题」。初始分数、贡献区间取值、跳题及缺题回退待确认。可与固定题量版比较耗时、完成率与短板识别一致性。

## 原图索引

- [01 · 从竞品思考差异化](assets/ai-pm-competition-cat/01.png)
- [02 · 什么是竞品](assets/ai-pm-competition-cat/02.png)
- [03 · 产品品味](assets/ai-pm-competition-cat/03.png)
- [04 · 分析核心](assets/ai-pm-competition-cat/04.png)
- [05 · 牛客题库](assets/ai-pm-competition-cat/05.png)
- [06 · 人人都是产品经理](assets/ai-pm-competition-cat/06.png)
- [07 · Product Management Exercises](assets/ai-pm-competition-cat/07.png)
- [08 · 差异化思考](assets/ai-pm-competition-cat/08.png)
- [09 · 自适应方向](assets/ai-pm-competition-cat/09.png)
- [10 · 简化 CAT](assets/ai-pm-competition-cat/10.png)
- [11 · 规则取舍](assets/ai-pm-competition-cat/11.png)
- [12 · CAT 提示词](assets/ai-pm-competition-cat/12.png)
- [13 · 与 LLM 协作](assets/ai-pm-competition-cat/13.png)
