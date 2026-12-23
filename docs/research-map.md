# 研究导读

[论文目录](../README.md) · [方法对照](comparisons.md)

## 信用究竟分给什么

即时奖励、长期轨迹、个体效用与因果贡献是不同对象。先核能否查询替换动作/联盟收益，再谈信用的公理或最优性。

[Submodular MARL](https://proceedings.mlr.press/v306/chen26dk.html) / [GWPO](https://arxiv.org/abs/2611.04774) / [MIRL-S / MIRL-D](https://arxiv.org/abs/2610.35736) / [Shapley / Banzhaf Machine](https://arxiv.org/abs/2611.03301)

## 通信内容与拓扑分开评价

状态重建、可达骨架和安全承诺解决不同问题。应同时报告真实消息送达、部署同步假设和端到端回报。

[LMAC](https://proceedings.mlr.press/v306/bae26c.html) / [SOPS](https://proceedings.mlr.press/v306/deng26n.html) / [Contract Shielding](https://arxiv.org/abs/2612.00538) / [s³](https://arxiv.org/abs/2611.08615)

## 离线相关性如何保留

联合行为的条件score与分解Q的执行精炼走不同路线；需把数据覆盖、动作分解误差及部署计算放在同一协议中。

[OMSD](https://proceedings.mlr.press/v306/qiao26d.html) / [SCOUT](https://arxiv.org/abs/2610.02554) / [ROSE / SOS-MD](https://proceedings.mlr.press/v306/chen26gk.html)

## 未见团队不止是增加人数

任务自动机、目标集合、合作伙伴和外生对手机制对应不同分布漂移；规模迁移、未见惯例与持续遗忘分别测试。

[ACC-MARL](https://proceedings.mlr.press/v306/yalcinkaya26a.html) / [SALT](https://arxiv.org/abs/2611.09644) / [MEAL](https://proceedings.mlr.press/v306/tomilin26a.html) / [LEICA](https://arxiv.org/abs/2611.22067)

## 安全约束由哪里保证

模型估计成本、低回报测试和支持集合上的形式化shield提供不同层次证据。平均成本满足不等于每条轨迹安全。

[CA-MAMBA](https://arxiv.org/abs/2610.21319) / [DisQ](https://arxiv.org/abs/2611.27368) / [Contract Shielding](https://arxiv.org/abs/2612.00538)

## 语言角色是否真正共同学习

区分共享参数的多角色RL、在线攻防、团队相对优化与仅提示编排；同时记录裁判偏差和推理预算。

[DECOR](https://proceedings.mlr.press/v306/chen26gp.html) / [SELF-REDTEAM](https://proceedings.mlr.press/v306/liu26bn.html) / [s³](https://arxiv.org/abs/2611.08615)

## 中央训练到底帮助了哪一步

COMA用全局Q估计反事实优势，MADDPG让critic看到其他体动作，VDN用加性结构支持局部贪心；三者不是同一信用定义。HPS进一步处理参数共享的径向冲突，MARS约束策略更新的概率比。先区分价值表达、优势估计、共享梯度和更新步幅，再设计消融。

[VDN](https://arxiv.org/abs/1706.05296) / [COMA](https://arxiv.org/abs/1705.08926) / [MADDPG](https://arxiv.org/abs/1706.02275) / [HPS](https://proceedings.mlr.press/v306/fu26k.html) / [MARS](https://arxiv.org/abs/2605.09212)

## 伙伴泛化是否被测试协议掩盖

ROTATE控制训练伙伴能力与逐状态regret，UPD按回报变异生成课程，ICRL4AHT直接测固定未知伙伴下历史增加后的收益。合作能力强的测试伙伴可自行完成任务，高平均回报可能不来自ego适应；布局和伙伴的双重变化应另设测试。

[ROTATE](https://arxiv.org/abs/2505.23686) / [UPD / JUPD](https://proceedings.mlr.press/v306/ruhdorfer26a.html) / [ICRL4AHT](https://proceedings.mlr.press/v306/jing26d.html) / [MIX](https://arxiv.org/abs/2605.31318)

## 安全结论需要怎样的证据

异常成员AUC、队列稳定、规范指导、长期平均资源约束和最终语言输出ASR对应不同失效。分别记录训练可见信息、已知安全baseline、攻击预算、污染率、图连通及时间范围，不能把某一代理指标替代完整部署安全。

[BARD-MARL](https://arxiv.org/abs/2606.20701) / [Resilient Service MARL](https://proceedings.mlr.press/v306/jiang26u.html) / [HyPOLE](https://proceedings.mlr.press/v306/rafieioskouei26a.html) / [StateAug-Consensus](https://arxiv.org/abs/2605.30461) / [AdvEvo-MARL](https://proceedings.mlr.press/v306/pan26p.html)

## 优势方差下降是否就是信用更准确

先明确估计对象：联合历史critic利用伙伴信息，TOCA剔除外生事件项，POW-QMIX筛选潜在最优动作。优势标量方差、策略梯度方差和个体因果贡献是三种量；混合系数、critic误差和伙伴历史可用性决定结论能否转移。

[COMA](https://arxiv.org/abs/1705.08926) / [COSAC](https://arxiv.org/abs/2604.17693) / [Joint-history Critics](https://arxiv.org/abs/2610.34799) / [TOCA](https://arxiv.org/abs/2610.02847) / [POW-QMIX](https://arxiv.org/abs/2405.08036)

## 共同目标如何影响探索与伙伴非平稳性

S²Q用次优动作信息改变协调更新，Independent CRL以未来目标表征学习共享策略，SRPO把伙伴策略的不确定性写入风险目标。分别检查训练通信、目标构造和风险范围，避免把共享参数或共同奖励直接视为已解决信用问题。

[S²Q](https://arxiv.org/abs/2602.17062) / [Independent CRL](https://arxiv.org/abs/2509.10656) / [SRPO](https://arxiv.org/abs/2602.21515)

## 世界模型节省的到底是哪种预算

LION减少真实交互但增加想象转移；物理交通模型的等待时间并未全面改善；MPIL依赖模型差异及覆盖条件；CoFlow少步采样与CODA数据扩增分别改变部署计算和训练分布。比较真实样本、生成样本、训练耗时与在线推理四种成本。

[LION](https://arxiv.org/abs/2612.03884) / [Physics-informed Traffic WM](https://arxiv.org/abs/2608.17739) / [MPIL World Model](https://arxiv.org/abs/2610.39576) / [CoFlow](https://arxiv.org/abs/2605.01457) / [CODA](https://arxiv.org/abs/2604.23308)

## 未见人数、未见任务与持续学习怎样区分

STAIRS-Former考察未见单位数量，MT Oryx/Sable比较多任务序列建模，COMAD在有任务边界与标识的连续任务流中划分技能。规模泛化、任务语义迁移、遗忘控制分别报告，状态密度相似不自动代表技能可复用。

[STAIRS-Former](https://arxiv.org/abs/2603.11691) / [MT Oryx / Sable](https://arxiv.org/abs/2609.03667) / [COMAD](https://arxiv.org/abs/2606.25389) / [ICRL4AHT](https://proceedings.mlr.press/v306/jing26d.html)

## 语言多角色训练怎样构造比较组

先区分角色提示、独立策略和共享模型。Salus只强化DR/SC，MARS-SQL的验证器以SFT训练，AT-GRPO按角色轮次构组，MetaAgent-X嵌套设计与执行采样，SPIRAL按游戏和位置归一化。不能把不同采样预算及最优分支状态直接视为同一训练协议。

[Salus](https://proceedings.mlr.press/v306/gao26c.html) / [MARS-SQL](https://proceedings.mlr.press/v306/yang26dh.html) / [Stronger-MAS / AT-GRPO](https://arxiv.org/abs/2510.11062) / [MetaAgent-X](https://arxiv.org/abs/2605.14212) / [SPIRAL](https://arxiv.org/abs/2506.24119)

## 理论结论依赖哪个信息结构

BATPAL区分攻击类型信念与约束优化，f-MORNA-VI假设矩形不确定集及有限表格空间，H-MARFE研究分布式独立MDP探索。先辨明交互博弈、共享数据的独立探索与有限样本理论，再判断能否解释深度MARL实验。

[BATPAL](https://iclr.cc/virtual/2026/poster/10010539) / [f-MORNA-VI](https://arxiv.org/abs/2508.02948) / [H-MARFE](https://arxiv.org/abs/2602.01453)

## 监督与自主性在哪里对齐

Oversight Game把请求和监督作为两策略，但保证依赖共享奖励或potential/ask-burden等结构；CREW则学习多主体离散动作控制，MARCH更新共享语言策略的生成与核查。先辨控制层、谁更新，以及安全或证据判据的来源。

[Oversight Game](https://proceedings.mlr.press/v306/overman26b.html) / [CREW](https://aclanthology.org/2026.emnlp-main.2052/) / [MARCH](https://aclanthology.org/2026.acl-long.1828/)

## 伙伴与模拟器怎样进入训练分布

CooT从偏好伙伴及响应轨迹蒸馏上下文策略，Simulator Collapse直接比较冻结伙伴与共同训练，MARSHAL考察不同游戏角色的迁移。跨回合context、训练伙伴更新和测试角色更换分别解释。

[CooT](https://proceedings.mlr.press/v306/wang26ag.html) / [Simulator Collapse / Co-Training](https://aclanthology.org/2026.emnlp-main.790/) / [MARSHAL](https://arxiv.org/abs/2510.15414)

## 新生成策略究竟改变了哪个预算

DiCoDe设计环境，OMAD在线生成动作，MAC-Flow把联合教师蒸馏为单步局部策略，DMAWM在潜空间想象。分别列设计/真实交互/生成/部署四类成本，避免只用样本步数概括效率。

[DiCoDe](https://proceedings.mlr.press/v306/li26b.html) / [OMAD](https://proceedings.mlr.press/v306/li26jv.html) / [MAC-Flow](https://arxiv.org/abs/2511.05005) / [DMAWM](https://proceedings.mlr.press/v306/xue26e.html)

## 均衡结论怎样对应评估指标

Linear MAIL用Nash gap和交互专家，库存自博弈用数值单方偏离，RSPG采用更强完美信息响应类，鲁棒TD仅保证平滑驻点。奖励稳定、低可利用性和精确NE是不同证据。

[Linear MAIL / DQN-Explore-BC](https://proceedings.mlr.press/v306/viano26a.html) / [Competitive Newsvendor PPO](https://proceedings.mlr.press/v306/kock26a.html) / [RSPG / MFAX](https://proceedings.mlr.press/v306/wibault26a.html) / [Average-Reward Robust MGs](https://proceedings.mlr.press/v306/roch26b.html)

## 奖励结构与分工价值

[HetGPS](https://arxiv.org/abs/2506.09434)把一个任务中成员贡献的聚合方式，与多个任务之间的聚合方式分开建模。每个目标取最大成员贡献、跨目标取最小完成度时，团队需要让不同成员覆盖不同目标；奖励结构直接创造了分工需求。任务内采用Schur凹聚合时，同构努力分配也能达到该静态模型的最优值，提供了选择共享策略的结构线索。

Multi-goal-capture与2v2 Tag实验以9个种子、30M训练帧检验这些奖励组合。观测范围扩大后，共享网络也能借助不同局部输入形成不同行为。比较角色策略时，把奖励聚合、观测信息和参数共享分别作为变量，同时记录个体行为与团队收益，可以定位专业化的实际来源；HetGPS进一步展示了围绕异质收益直接搜索环境参数的路线。

## 更新对象、生成内容与评价参照

[GOAT](https://arxiv.org/abs/2504.15457)在冻结伙伴解码器外更新潜变量对抗器与Cooperator；[SeqWM](https://arxiv.org/abs/2509.13095)学习局部动力学，在执行中传递规划轨迹；[COMAL](https://arxiv.org/abs/2410.23223)在内层偏好博弈阶段后移动参照。三类方法把适应放在交互的不同环节。

比较时分别记录实际更新的参数、执行时传递的信息以及评价进展的参照。伙伴来源与真人划分、规划延迟与传感支持、偏好oracle身份分别形成对应场景的具体控制变量。

## 奖励作用范围、学习节奏与协作技能接口

[DecompGAIL](https://arxiv.org/abs/2510.06913)组织判别奖励的作用范围，[ShapeLLM](https://arxiv.org/abs/2510.08255)改变共同学习的时间尺度，[IARO](https://arxiv.org/abs/2512.24827)用团队相对状态构造可调用的协作技能。三类方法将贡献归属、非平稳交互和技能组织问题落实到训练信号、更新日程和执行接口。

奖励研究保存各交互项及其权重；塑造研究保存对手每次更新前后的响应；选项研究记录启动共识、共享信息和预训练成本。沿着这些对象组织消融，能够将方法改动连接到具体机制和部署预算。

## 伙伴来源、执行接口与反馈学习

[AHT-HD](https://arxiv.org/abs/2612.08646)度量代理伙伴族的覆盖；[DLM](https://arxiv.org/abs/2604.23557)把离线轨迹接到可执行语言动作；[WaltzRL](https://arxiv.org/abs/2510.08240)联合训练回答与反馈；[HILA](https://arxiv.org/abs/2603.07972)将求助策略和专家监督联系起来。四条路线分别明确了伙伴分布、动作约束、反馈效果与外部信息来源。

比较时保留伙伴构建数据、训练和执行可见信息、反馈判别器以及专家调用预算。共享测试游戏、首次生成错误、独立评审和训练后底座替换分别提供对应的控制实验，帮助定位协作收益来自哪个接口。

## 伙伴意图、动作承诺与控制日程

Subteam BN把父节点动作作为条件，QUEST共享尚未完成的路线，MARL2Grid-TR则通过idle规则改变策略接管环境的时机。它们分别提供依赖范围、意图信息与决策时钟三个实验接口。固定信息量与总计算预算后，可按等待父动作的时间、路线重复覆盖、连续干预机会及最终任务完成评价协作。表格固定DAG理论、动态图深度控制、路线级Q学习和电网系统约束各按自身协议比较。

## 群组参照、有效路径与资源分配

MHGPO的异质群组改变相对优势参照，CoRAG把同一回答反馈转换为排序与生成两种更新；MotifAgent以正确动作集合提供多路径监督，GT-PMARL将角色负荷写入选择状态。比较时同时固定候选/rollout数量、上游信息与参数更新权限，再以角色替换、集合覆盖和预算曲线观察系统收益。重建、事实问答与现场团队评价各自保留任务目标、统计单位和信息范围。

## 联合分布支持与自举课程

MoSDOT把教师源噪声、联合模式和局部执行接口串联，MAE把生成问题、质量筛选与共享参数更新串联。前者可沿模式覆盖、共同随机信号和预处理预算比较；后者可沿题目池、评分校准和角色更新比较。固定信息权限及总预算后，再观察独立任务回报与长期行为分布，有助于连接离线支持、角色学习与持续协作。

## 长时协作的计分与接口对齐

ALEM将基础成就、协作成就和时序约束分别显式化，并在同一环境中提供符号RL与文本LLM参照。研究可按地图种子、难度、角色权限和调用预算组织配对实验，保留不同奖励分母、任务类型与统计单位，再分析外部记忆、消息和策略更新怎样改变协作。
