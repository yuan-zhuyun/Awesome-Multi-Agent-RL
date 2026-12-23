# 时间线与发展重点

[论文目录](../README.md)

ICLR2026为4月，ICML与ACL为7月；首次预印本与正式会议时间分别保留。

| 年月 | 发展重点 | 方法变化与条件 | 论文 |
| --- | --- | --- | --- |
| 2017-05 / 2018正式 | 反事实信用与中央训练 | COMA将自身动作边际化，中央Q训练共享局部策略；AAAI正式正文与后来的预印本修订分开。 | [COMA](https://arxiv.org/abs/1705.08926) |
| 2017-06 | 局部执行的两种基础结构 | MADDPG使用联合动作critic，VDN限制为加性价值；前者处理合作/竞争，后者面向共享团队奖励，不是同一反事实定义。 | [MADDPG](https://arxiv.org/abs/1706.02275) / [VDN](https://arxiv.org/abs/1706.05296) |
| 2018-07 | 从联合值到可分散贪心执行 | QMIX用单调混合扩大VDN表达，但没有解决任意非单调团队互作。 | [QMIX](https://proceedings.mlr.press/v80/rashid18a.html) |
| 2021-03 / 2022 | 强基线与训练口径 | MAPPO先预印本、后NeurIPS2022 Datasets and Benchmarks发表。局部/全局特征和数据复用可改变算法排序。 | [MAPPO / IPPO](https://arxiv.org/abs/2103.01955) |
| 2025-05首稿 / 2026会议 | 把训练伙伴纳入优化 | ROTATE以逐状态regret与合作能力生成伙伴；2025首稿和2026正式录用不重复计数。 | [ROTATE](https://arxiv.org/abs/2505.23686) |
| 2025-06首稿 / 2026会议 | 稀疏奖励下持续共同影响 | FIM将模型反事实影响、eligibility trace及状态差分熵结合；探索代理与因果贡献评价分开。 | [FIM](https://arxiv.org/abs/2506.19417) |
| 2026-04首稿 / 2026会议 | 顺序团队的下游响应信用 | COSAC把prefix条件优势拆为直接/间接部分；加性奖励拟合、批内固定prefix和真实环境调用预算限定结论。 | [COSAC](https://arxiv.org/abs/2604.17693) |
| 2026-04 | 协作更新与鲁棒类型 | S²Q与POW-QMIX调整价值学习；BATPAL把未知攻击类型纳入信念与约束，理论保证须核查其实际优化近似。 | [S²Q](https://arxiv.org/abs/2602.17062) / [POW-QMIX](https://arxiv.org/abs/2405.08036) / [BATPAL](https://iclr.cc/virtual/2026/poster/10010539) |
| 2026-04 | 历史表征与角色分组 | ICLR研究覆盖双历史离线协作、共享语言角色组相对训练以及零和自博弈；分清部署通信、训练通信和共享参数。 | [STAIRS-Former](https://arxiv.org/abs/2603.11691) / [Stronger-MAS / AT-GRPO](https://arxiv.org/abs/2510.11062) / [SPIRAL](https://arxiv.org/abs/2506.24119) |
| 2026-04 | 联合轨迹生成与数据扩增 | CODA用生成器扩充离线联合行为；策略引导与真实on-policy分布存在差别，应保留数据质量负例。 | [CODA](https://arxiv.org/abs/2604.23308) |
| 2026-04 | 联合生成到局部单步 | MAC-Flow以可计算蒸馏误差控制联合教师与分散策略差，不假设任意相关动作都能无损因子化。 | [MAC-Flow](https://arxiv.org/abs/2511.05005) |
| 2026-04 | 游戏角色内回报 | MARSHAL按turn累加再player分组中心化，检验竞争/合作游戏能力在不同协作接口中的迁移。 | [MARSHAL](https://arxiv.org/abs/2510.15414) |
| 2026-05 | 指令中断、更新几何与意图适应 | MA VIC改切换处bootstrap，MARS改ratio屏障，MIX按任务混合意图表示；三者操作的对象分别是目标续接、策略步幅和观测表示。 | [MA VIC](https://arxiv.org/abs/2605.12655) / [MARS](https://arxiv.org/abs/2605.09212) / [MIX](https://arxiv.org/abs/2605.31318) |
| 2026-05 | 分布式平均约束 | 以乘子增广局部状态，在可分动力学下结合局部策略与邻居共识；固定步长残差和平均约束可行性分别检查。 | [StateAug-Consensus](https://arxiv.org/abs/2605.30461) |
| 2026-05 | 少步生成与嵌套设计 | CoFlow压缩联合轨迹采样；MetaAgent-X同时学习角色设计与执行，但总rollout预算变化不能忽略。 | [CoFlow](https://arxiv.org/abs/2605.01457) / [MetaAgent-X](https://arxiv.org/abs/2605.14212) |
| 2026-06 | 训练后的异常成员诊断 | BARD-MARL表明结构行为与通信不确定性各有适用攻击；定位异常和有益缓解需要分别验证。 | [BARD-MARL](https://arxiv.org/abs/2606.20701) |
| 2026-06 | 异质观察与带宽 | HetNet组合不同观察编码器和二进制通信，分开看噪声、成员热启动和训练样本预算。 | [HetNet / MAH-PPO](https://arxiv.org/abs/2606.20962) |
| 2026-07 | 共享表示与异质角色 | 从统一共享参数走向角色条件投影；完全划分理论与实践近似矩阵分列。 | [Dspic](https://proceedings.mlr.press/v306/li26it.html) |
| 2026-07 | 更细的团队结构 | 次模奖励、自动机任务和连续学习基准各自限制问题结构，以换取可解释的保证或可测的迁移。 | [Submodular MARL](https://proceedings.mlr.press/v306/chen26dk.html) / [ACC-MARL](https://proceedings.mlr.press/v306/yalcinkaya26a.html) / [MEAL](https://proceedings.mlr.press/v306/tomilin26a.html) |
| 2026-07 | 通信与离线联合行为 | 协议重建、稀疏拓扑与顺序条件score分别处理内容、边选择和数据相关性。 | [LMAC](https://proceedings.mlr.press/v306/bae26c.html) / [SOPS](https://proceedings.mlr.press/v306/deng26n.html) / [OMSD](https://proceedings.mlr.press/v306/qiao26d.html) |
| 2026-07 | 语言角色共同优化 | 检索角色奖励和在线攻防扩大MARL任务对象，同时引入裁判和能力保持成本。 | [DECOR](https://proceedings.mlr.press/v306/chen26gp.html) / [SELF-REDTEAM](https://proceedings.mlr.press/v306/liu26bn.html) |
| 2026-07 | 伙伴生成与测试协议共同成熟 | UPD降低显式伙伴训练需求；ICRL4AHT的负结果促使把高回报与测试时适应分开，TABX提供可控的结构变化。 | [UPD / JUPD](https://proceedings.mlr.press/v306/ruhdorfer26a.html) / [ICRL4AHT](https://proceedings.mlr.press/v306/jing26d.html) / [TABX](https://proceedings.mlr.press/v306/lee26az.html) |
| 2026-07 | 可迁移角色与离线上下文 | HPS分离共享方向和个体幅度，GTR组织跨规模角色，D²TR分离任务与角色上下文；额外标签、LLM和交互成本仍在。 | [HPS](https://proceedings.mlr.press/v306/fu26k.html) / [GTR](https://proceedings.mlr.press/v306/yao26i.html) / [D²TR](https://proceedings.mlr.press/v306/yuan26m.html) |
| 2026-07 | 不同安全与博弈对象的精确边界 | 规范指导、预算攻击、语言攻防、队列稳定和风险调整均衡分别扩展可靠性研究；指标与假设不能互相替代。 | [HyPOLE](https://proceedings.mlr.press/v306/rafieioskouei26a.html) / [BHEA / BHEA-AT](https://proceedings.mlr.press/v306/jiang26ba.html) / [AdvEvo-MARL](https://proceedings.mlr.press/v306/pan26p.html) / [Resilient Service MARL](https://proceedings.mlr.press/v306/jiang26u.html) / [Risk-Averse AC](https://proceedings.mlr.press/v306/zhang26ei.html) / [Preference Stability](https://proceedings.mlr.press/v306/abbadi26a.html) |
| 2026-07 | 语言协作与持续技能 | ICML研究扩展到医疗角色、SQL代理和任务流技能复用；分别核查模拟判官、验证器增量以及任务边界依赖。 | [Salus](https://proceedings.mlr.press/v306/gao26c.html) / [MARS-SQL](https://proceedings.mlr.press/v306/yang26dh.html) / [COMAD](https://arxiv.org/abs/2606.25389) |
| 2026-07 | 物理预测补偿稀疏信令 | PL-MARL以历史物理状态预测降低通信频率；推理时延、覆盖与显式安全约束分别评估。 | [PL-MARL](https://arxiv.org/abs/2607.22109) |
| 2026-07 | 环境作为设计变量 | DiCoDe将投影生成与策略critic蒸馏连接；比较样本预算而非未经同硬件核对的墙钟。 | [DiCoDe](https://proceedings.mlr.press/v306/li26b.html) |
| 2026-07 | 在线与想象模型 | OMAD处理隐式策略熵，DMAWM处理潜状态的信息结构；学习效率须同时报告去噪/想象开销。 | [OMAD](https://proceedings.mlr.press/v306/li26jv.html) / [DMAWM](https://proceedings.mlr.press/v306/xue26e.html) |
| 2026-07 | 层级规划与信用接口 | HiMAP以事务共享状态补协作，Strat-Reasoner以对手推理代理补回报信号，TeamTR控制更新后的上下文漂移。 | [HiMAP-Travel](https://proceedings.mlr.press/v306/bui26b.html) / [Strat-Reasoner](https://proceedings.mlr.press/v306/he26u.html) / [TeamTR](https://proceedings.mlr.press/v306/xie26o.html) |
| 2026-07 | 表格及代码多角色学习 | Mixture-of-Minds采用分阶段伪金监督，MARS²采用搜索节点信用；数据筛选和搜索预算决定比较含义。 | [Mixture-of-Minds](https://aclanthology.org/2026.acl-long.112/) / [MARS²](https://aclanthology.org/2026.acl-long.1538/) |
| 2026-07 | 自检与交互式心智评估 | MARCH训练共享生成/核查，Decrypto提供词义协作与拦截诊断；模型一致性不等于事实或真实意图正确。 | [MARCH](https://aclanthology.org/2026.acl-long.1828/) / [Decrypto](https://proceedings.mlr.press/v306/lupu26a.html) |
| 2026-07 | 伙伴表征与监督协议 | CooT从响应轨迹蒸馏，MARTA选择故障时机，Oversight Game学习监督请求，三者改变不同的协作接口。 | [CooT](https://proceedings.mlr.press/v306/wang26ag.html) / [MARTA](https://proceedings.mlr.press/v306/mguni26a.html) / [Oversight Game](https://proceedings.mlr.press/v306/overman26b.html) |
| 2026-07 | 均衡证据细化 | 模仿专家、双层激励、鲁棒TD和均值场历史方法各有信息oracle；不以回报稳定替代Nash gap。 | [Linear MAIL / DQN-Explore-BC](https://proceedings.mlr.press/v306/viano26a.html) / [PANDA](https://proceedings.mlr.press/v306/zheng26d.html) / [Average-Reward Robust MGs](https://proceedings.mlr.press/v306/roch26b.html) / [RSPG / MFAX](https://proceedings.mlr.press/v306/wibault26a.html) / [Competitive Newsvendor PPO](https://proceedings.mlr.press/v306/kock26a.html) |
| 2026-08 | 开放成员下的结构化覆盖 | SubMAPL令连续扩展的采样与categorical执行一致；一般Markov动态下保留未控制的长期benchmark mismatch，而非泛称统一近似保证。 | [SubMAPL](https://arxiv.org/abs/2608.14390) |
| 2026-08 | 物理世界模型辅助交通 | 固定SUMO场景中结合守恒与车辆跟驰先验；预测和主要交通量改善，但平均等待时间存在负例。 | [Physics-informed Traffic WM](https://arxiv.org/abs/2608.17739) |
| 2026-09 | 任务多样性与序列容量 | MT Oryx/Sable研究多任务联合自回归学习，任务数和数据规模需独立控制。 | [MT Oryx / Sable](https://arxiv.org/abs/2609.03667) |
| 2026-10 | 把执行计算作为旋钮 | SCOUT在固定行为先验上增加精炼步数，须同时测数据覆盖误差与部署耗时。 | [SCOUT](https://arxiv.org/abs/2610.02554) |
| 2026-10 | 训练信息与目标的适配 | MIRL学习个体目标权重，TANDEM门控全局/局部优势，CA-MAMBA把成本建模放入想象学习。 | [MIRL-S / MIRL-D](https://arxiv.org/abs/2610.35736) / [TANDEM](https://arxiv.org/abs/2610.37592) / [CA-MAMBA](https://arxiv.org/abs/2610.21319) |
| 2026-10 | 非平稳、模型差异与逻辑规划 | TOCA、联合历史critic、MPIL与SpecMAGIC分别处理事件、伙伴、离线模型偏差和逻辑分工；各自信息结构不能混同。 | [TOCA](https://arxiv.org/abs/2610.02847) / [Joint-history Critics](https://arxiv.org/abs/2610.34799) / [MPIL World Model](https://arxiv.org/abs/2610.39576) / [SpecMAGIC](https://arxiv.org/abs/2610.30443) |
| 2026-10 | 协作流程与模拟器分布 | CREW用轻量多主体控制器选择文献动作，Simulator Collapse检验冻结伙伴模式利用；最终数字须连同panel/引用/预算定义。 | [CREW](https://aclanthology.org/2026.emnlp-main.2052/) / [Simulator Collapse / Co-Training](https://aclanthology.org/2026.emnlp-main.790/) |
| 2026-11 | 从瞬时奖励到轨迹记忆 | GWPO用窗口前曲率给记忆长度一个可分析的收益与计算代价。 | [GWPO](https://arxiv.org/abs/2611.04774) |
| 2026-11 | 不同开放性分别建模 | 联盟内部/外部团队、外生对手机制和目标群体分配不可用同一泛化分数概括。 | [Shapley / Banzhaf Machine](https://arxiv.org/abs/2611.03301) / [LEICA](https://arxiv.org/abs/2611.22067) / [SALT](https://arxiv.org/abs/2611.09644) |
| 2026-11 | 可靠探索与收敛边界 | 充分优势约束、强熵条件和局部驻点之间的距离，决定理论能否用于实践结论。 | [EFXPLORER](https://arxiv.org/abs/2611.07066) / [Networked Average-Reward AC](https://arxiv.org/abs/2611.04072) |
| 2026-11 | 安全测试与通信承诺 | 从初态分歧挑选测试，到在已知抽象上对通信和动作做全支持认证，证据强度与建模成本不同。 | [DisQ](https://arxiv.org/abs/2611.27368) / [Contract Shielding](https://arxiv.org/abs/2612.00538) |
| 2026-11 → 2026-12修订 | 小群体训练后的通信扩展 | s³把团队作为相对优化单位；信息聚合与并行搜索对共享奖励的需要不同，六个评估种子仍来自单次训练。 | [s³](https://arxiv.org/abs/2611.08615) |
| 2026-12 | 子团队模型与交互效率 | LION在固定SMAC任务上以短期潜空间想象减少真实交互，额外生成量与未见伙伴覆盖仍需核查。 | [LION](https://arxiv.org/abs/2612.03884) |

## 可学习课程与视频协作

| 首次预印本 | 正式出处 | 研究方向 |
| --- | --- | --- |
| 2025-08-07 | ICLR 2026 | [R-Zero](https://arxiv.org/abs/2508.05004) — 交替强化挑战器和解题器，以求解一致性塑造问题课程，连接多策略共演化与伪标签质量。 |
| 2025-11-24 | CVPR 2026 | [VideoChat-M1](https://arxiv.org/abs/2511.19524) — 通过共享记忆交换工具计划和视频线索，用多策略GRPO及随机通信图训练可修改的协作取证过程。 |

## 专业化、角色与反馈

| 年月 | 正式出处 | 研究方向 |
| --- | --- | --- |
| 2025-10 | ICLR 2026 | [CoMAS](https://arxiv.org/abs/2510.08529) — 将求解、批评和评分作为可轮换的交互角色，以互补奖励分别强化各主体策略。 |
| 2026-04 | ICLR 2026 | [MARTI](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e045c55a71fb4fc04d9a20579415247d-Abstract-Conference.html) — 把集中交互、按主体奖励分配和分布式策略更新连接成可配置的多模型强化训练框架。 |
| 2025-06 | ICLR 2026 | [HetGPS / Reward Curvature](https://arxiv.org/abs/2506.09434) — 用任务内和任务间奖励聚合的曲率解释异质分工的收益，并搜索能放大该收益的环境参数。 |
| 2025-05 | ICLR 2026 | [MMedAgent-RL](https://arxiv.org/abs/2506.00555) — 分别强化分诊与最终决策策略，以专家答案的可靠性构造课程并调节决策策略熵。 |
| 2025-09 | ICLR 2026 | [Vision-Zero](https://arxiv.org/abs/2509.25541) — 在看图平民与空白图间谍的信息不对称游戏中交替训练线索生成和身份识别策略。 |

## 伙伴课程、计划与偏好参照

| 首次公开 | 正式出处 | 发展重点 |
| --- | --- | --- |
| 2025-09 | ICLR 2026 | [SeqWM](https://arxiv.org/abs/2509.13095) — 将各主体的局部世界模型与MPPI规划按顺序连接，通过预测轨迹传递行动意图。 |
| 2025-04 | ICLR 2026 | [GOAT](https://arxiv.org/abs/2504.15457) — 在冻结的合作伙伴VAE中训练潜变量对抗器，以伙伴自博弈与交叉配合的回报差构造在线课程。 |
| 2024-10 | ICLR 2026 | [COMAL](https://arxiv.org/abs/2410.23223) — 以移动KL参照的正则零和子博弈组织偏好自博弈，连接稳定更新与原始偏好博弈的最后迭代。 |

## 分解奖励、对手塑造与联合技能

| 首次公开 | 正式出处 | 发展重点 |
| --- | --- | --- |
| 2025-12 | ICLR 2026 | [IARO](https://arxiv.org/abs/2512.24827) — 学习围绕团队Fermat状态的多维相对表示，以图Laplacian特征向量发现共同执行的协作选项。 |
| 2025-10 | ICLR 2026 | [DecompGAIL](https://arxiv.org/abs/2510.06913) — 把交通判别奖励拆为车辆—地图与车辆—邻车两部分，以距离加权社会奖励训练共享策略。 |
| 2025-10 | ICLR 2026 | [ShapeLLM](https://arxiv.org/abs/2510.08255) — 用结构化行动统计跨越对手多次PPO更新，让语言策略学习影响后续交互轨迹。 |

## 伙伴代理、决策模型与协作反馈

| 首次公开 | 正式出处 | 发展重点 |
| --- | --- | --- |
| 2026-12 | NeurIPS 2026 | [AHT-HD](https://arxiv.org/abs/2612.08646) — 从无惯例标签的人类示范学习潜在伙伴，结合自博弈与交叉配合搜索，审计代理伙伴族的行为覆盖。 |
| 2026-04 | ICML 2026 | [DLM](https://arxiv.org/abs/2604.23557) — 将多智能体离线轨迹转成观测—动作对话，以SFT和基于离线回报、可执行性的GRPO训练统一决策模型。 |
| 2026-03 | ICLR 2026 | [HILA](https://arxiv.org/abs/2603.07972) — 共享元策略在采纳同行、重新生成与外部求助间选择，结合组相对策略更新和专家轨迹监督。 |
| 2025-10 | ICLR 2026 | [WaltzRL](https://arxiv.org/abs/2510.08240) — 联合训练对话与反馈智能体，用修订前后的回答奖励差指导反馈，并学习何时启动回答修订。 |

## 结构化依赖与决策时钟

| 条目日期 | 正式出处 | 发展重点 |
| --- | --- | --- |
| 2026-12 | NeurIPS 2026 | [QUEST](https://arxiv.org/abs/2612.04948) — 以共享后验和伙伴承诺路线构成claim map，训练异步图Q策略评估每段搜索路线之后的团队状态。 |
| 2026-04 | ICLR 2026 | [Subteam BN](https://openreview.net/forum?id=Tke3BVwUz6) — 用子团队内的贝叶斯网络策略保留动作相关性，再以距离与边预算动态组织协作范围。 |
| 2026-04 | ICLR 2026 | [MARL2Grid-TR](https://openreview.net/forum?id=mpAMH1OyMO) — 在输电网拓扑重构与再调度任务中联合配置控制分区、可观测性、专家空闲启发式和系统安全成本。 |

## 群组参照与有效动作集合

| 条目日期 | 正式出处 | 发展重点 |
| --- | --- | --- |
| 2026-07 | ACL 2026 | [MHGPO](https://aclanthology.org/2026.acl-long.1399/) — 共享语言模型承担查询改写、文档选择和回答角色，用跨轨迹群组归一化与下游奖励回传联合训练。 |
| 2026-07 | Findings of ACL 2026 | [CoRAG](https://aclanthology.org/2026.findings-acl.2157/) — 把重排与生成共同接到回答成功奖励，分别更新文档排序代理与语言生成策略。 |
| 2026-07 | Findings of ACL 2026 | [MotifAgent](https://aclanthology.org/2026.findings-acl.2023/) — 把分子片段表示为共享策略主体，用集合式行为克隆、拓扑反馈与MAPPO学习可行连接。 |
| 2026-07 | Findings of ACL 2026 | [GT-PMARL](https://aclanthology.org/2026.findings-acl.1920/) — 以PU质量先验组织角色—工具候选，并让角色策略结合任务收益与团队负荷进行分配。 |

## 教师路由与角色课程

| 条目日期 | 正式出处 | 发展重点 |
| --- | --- | --- |
| 2026-10 | NeurIPS 2026 | [MoSDOT](https://arxiv.org/abs/2610.10087) — 用半离散最优传输将源噪声分配给联合行动模式，再蒸馏为局部一步策略，并单独评价执行期共享随机信号。 |
| 2025-10 | EMNLP 2026 | [MAE](https://aclanthology.org/2026.emnlp-main.1734/) — 共享模型承担出题、解题与裁判角色，按角色归一化奖励并同步更新，用题目质量筛选维护自举课程。 |

## 程序化协作基准

| 条目日期 | 正式出处 | 发展重点 |
| --- | --- | --- |
| 2026-06 | NeurIPS 2026 | [ALEM](https://arxiv.org/abs/2606.08340) — 在程序生成的长时生存世界中调节同步、交接和角色专长要求，分别评价基础任务、协作成就与接口资源。 |
