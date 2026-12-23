# Awesome Multi-Agent Reinforcement Learning

多智能体强化学习论文与开源资源，覆盖信用分配、通信、离线协作、伙伴泛化、持续学习，以及语言智能体的角色训练与自博弈。收录2026年研究及经典基础，按研究内容分类、类内按年月倒序排列。

日期说明：条目年月按各篇的日期口径列示；首次预印本日期和正式出处分别记录。CSV/JSON中的空日期字段表示未知。

[研究导读](docs/research-map.md) · [方法对照](docs/comparisons.md) · [数据与指标](docs/benchmarks.md) · [时间线](docs/timeline.md) · [论文详解](docs/paper-notes.md) · [作者代码](docs/implementations.md) · [实现导航](docs/code-map.md) · [实验配置](docs/experiment-configs.md) · [网页](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![从联合轨迹到共享策略更新](assets/figures/mhgpo-fig-02.png)](assets/figures/mhgpo-fig-02.png)

**从联合轨迹到共享策略更新。** MHGPO将多智能体采样、终局奖励回传与共享骨干更新连接起来；组内比较沿角色之间的依赖组织训练信号。

图2 · Guanzhong Chen et al. · [Paper](https://aclanthology.org/2026.acl-long.1399/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](#数据与指标) · [作者代码与实现](#代码与数据) · [图源与许可](docs/figure-credits.md)

## News

专题更新标注资源修订日期；研究条目分别说明日期口径与正式出处。

- **2026-12-23 · 作者代码更新。** 补充[MADDPG官方实现](https://github.com/openai/maddpg)、固定版本和MPE训练入口，注明归档状态与重构后的复现限制。

- **2026-12-09 · 配置与预算专题更新。** [四项实现对照](docs/experiment-configs.md)梳理HILA参数覆盖、MAE角色批量重写、MoSDOT诊断预算，以及ALEM环境转移与主体样本计数。

- **2026-12-09 · 作者实现导航更新。** [源码导航](docs/code-map.md)连接论文与固定版本入口：HILA的协作动作、离线回报及GRPO/SFT，ALEM的游戏规则、语言封装与策略训练评价。

- **2026-12-09 · 长时协作评测专题更新。** [ALEM](https://arxiv.org/abs/2606.08340)提供程序生成的协作任务、训练后的MARL参照和独立基础/协作计分，连接时序要求、通信、记忆与角色分配。

- **2026-12-09 · 联合模式支持与自举课程专题更新。** [MoSDOT](https://arxiv.org/abs/2610.10087)对齐教师噪声与联合行动模式，并单列执行期共享信号；[MAE](https://aclanthology.org/2026.emnlp-main.1734/)结合角色归一化更新和题目质量筛选，研究共享模型的课程演化。

- **2026-12-09 · 角色反馈与可行候选集专题更新。** [MHGPO](https://aclanthology.org/2026.acl-long.1399/)以异质群组比较角色轨迹，[CoRAG](https://aclanthology.org/2026.findings-acl.2157/)交替更新排序与生成策略，[MotifAgent](https://aclanthology.org/2026.findings-acl.2023/)学习正确连接集合，[GT-PMARL](https://aclanthology.org/2026.findings-acl.1920/)将任务质量和负荷状态接入角色分配。

- **2026-12-09 · 协作接口与决策日程专题更新。** [Subteam BN](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e34a8bc77eb5f2006fff49071f6bad32-Abstract-Conference.html)以子团队和边预算组织动作依赖，[QUEST](https://arxiv.org/abs/2612.04948)用伙伴承诺路线支持异步搜索，[MARL2Grid-TR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d9a7358e7778a9c1facbfe53cb26e459-Abstract-Conference.html)联合比较控制分区、观测范围与idle日程。

- **2026-12-09 · 伙伴覆盖与反馈学习专题更新。** [AHT-HD](https://arxiv.org/abs/2612.08646)审计代理伙伴的惯例覆盖，[DLM](https://arxiv.org/abs/2604.23557)从离线轨迹训练可执行语言动作，[WaltzRL](https://arxiv.org/abs/2510.08240)联合训练回答与反馈，[HILA](https://arxiv.org/abs/2603.07972)连接求助策略与专家监督。

- **2026-12-09 · 交互奖励、学习节奏与协作技能专题更新。** [DecompGAIL](https://arxiv.org/abs/2510.06913)分解车辆—地图与车辆—邻车奖励，[ShapeLLM](https://arxiv.org/abs/2510.08255)跨越对手多次更新学习交互策略，[IARO](https://arxiv.org/abs/2512.24827)将团队相对状态转为联合选项。三项ICLR 2026研究分别连接奖励设计、共同适应与技能执行。

- **2026-12-02 · 开放团队中的想象学习。** [LION](https://arxiv.org/abs/2612.03884)只汇合可控成员观测，并在短想象轨迹中训练策略。每100真实步约对应45,000想象步；真实样本节省应与想象计算、单场景和塑形回报条件一起解读。
- **2026-11-30 · 用通信选择可认证合同。** [Contract Shielding](https://arxiv.org/abs/2612.00538)先公开选择episode合同，再限制局部动作支持。它把少量通信用于安全约束下的协调；保证依赖正确抽象与可靠广播，离线合同构建成本另计。
- **2026-11-17 · 从伙伴身份转向机制适应。** [LEICA](https://arxiv.org/abs/2611.22067)在留出机制上的总体胜率59.5±3.2，对MAPPO为34.5±3.0；自动分区在大规模任务中又明显落后于人工分区，揭示上下文表征是迁移的关键环节。
- **2026-11-05 · 团队相对奖励并非在所有任务上同样有效。** [s³](https://arxiv.org/abs/2611.08615)在信息聚合中观察到共享团队学习的明显收益，但探索任务的个体与共享奖励无显著差异。任务依赖结构、团队规模和训练重复数需一并比较。
- **2026-11-02 · 开放团队中的公理启发信用。** [Shapley / Banzhaf Machine](https://arxiv.org/abs/2611.03301)将个体价值总和约束与奖励塑形用于可控子团队；去除Efficiency约束的Banzhaf变体在未见成员类型上也可相当或更好，为比较信用公理的适用条件提供了反例。

## Research Insights

### 1. 表示与信用：让学习信号对应团队结构

- **交互结构与角色分组。** [COMA](https://arxiv.org/abs/1705.08926)固定其他成员动作，对自身动作求策略加权基线；[COSAC](https://arxiv.org/abs/2604.17693)将当前决策对下游响应的影响纳入顺序条件优势。沿着这条路线，信用模型开始同时描述“当前行动带来多少收益”和“它如何改变后续成员的行动”。COSAC的XOR任务给出了一个直接例子：向加性收益模型加入pairwise特征后，归一regret AUC由0.144降至0.084，交互项的表达能力直接影响学习效果。

  这为信用模型设计提供了清楚的切入点：先用可枚举任务辨认协作中的交互阶数，再选择特征、基线和采样方式。优势估计MSE、学习regret与奖励调用量可以分别衡量估计质量、策略收益和获取成本。语言团队还可以按顺序依赖的强弱组织任务，观察信用模型在哪类协作结构上最有价值。

  [DecompGAIL](https://arxiv.org/abs/2510.06913)将车辆—地图和车辆—邻车分别评分，再按距离汇总邻域奖励，把奖励的作用范围写进模型结构。固定轨迹、邻居数量与奖励尺度，分别改变判别输入和邻域聚合，可以分析信号方差、交互分布拟合与策略收益的联系。

  [MHGPO](https://aclanthology.org/2026.acl-long.1399/)在异质群组的不同局部输入之间比较轨迹，把改写、重排和回答共同接到终端奖励；[CoRAG](https://aclanthology.org/2026.findings-acl.2157/)则用回答成功反馈更新文档排序代理和生成策略。前者改变相对优势的参照群组，后者改变跨模块反馈的转换方式，提供了研究团队奖励怎样进入角色更新的两个接口。

  固定总rollout、底座与问题集合，分别改变分叉位置、局部输入相似度和反馈聚合，可以测量角色学习与系统成功之间的联系。再交叉替换训练后的角色、保留同一检索证据并统计终端采样次数，有助于分析角色自身能力、伙伴适应与额外计算各自带来的收益。


[![把回答结果反馈到排序与生成](assets/figures/corag-cooperative-fig-02.png)](assets/figures/corag-cooperative-fig-02.png)

**把回答结果反馈到排序与生成。** CoRAG从检索候选进入重排与生成，将回答任务奖励转换为重排采样/偏好信号并用于生成器GRPO更新。比较角色反馈时，可固定候选文档、Top-K和回答采样预算。

图2 · Lichang Song et al. · [Paper](https://aclanthology.org/2026.findings-acl.2157/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **联合教师与局部执行。** [MAC-Flow](https://arxiv.org/abs/2511.05005)以联合观察条件的flow教师学习离线动作分布，再蒸馏为局部单步策略，报告相对扩散方法平均14.5倍推理加速。SMACv1平均回报为15.6，与DoF相同；SMACv2分别为13.1和14.0。联合建模与局部执行之间，因而同时存在计算压缩和协作信息传递两个设计问题。

  [OMSD](https://proceedings.mlr.press/v306/qiao26d.html)和[SCOUT](https://arxiv.org/abs/2610.02554)提供了联合行为建模与执行精炼的其他路径。将联合教师、局部学生和执行精炼放在同一离线数据上比较，再按数据质量和伙伴变化分组，可以追踪动作相关性在各阶段的保留情况。固定观察下的蒸馏误差与完整轨迹回报共同提供了两种观察尺度，也便于选择部署步数与模型容量。

  [MoSDOT](https://arxiv.org/abs/2610.10087)先把噪声分配给回放中的联合行动模式，再蒸馏为局部一步策略。Landmark诊断把端点质量、路由一致性和学生模式覆盖分别观察，XOR诊断进一步用共享随机信号协调模式选择。这提供了沿教师目标、局部可见信息与执行相关性逐层分析协作的路径。

  固定回放、学生容量和训练预算，分别改变支持聚合、源噪声路由和公共信号维度，联合记录任务回报、模式覆盖与预处理成本。对共享信号加入时延、掉线和种子失步，再测试不同主体数量，可以研究哪些联合行为依赖公共协调资源，以及怎样为部署选择合适的信息接口。


[![从联合模式观察正则方向](assets/figures/omsd-fig-02.png)](assets/figures/omsd-fig-02.png)

**从联合模式观察正则方向。** OMSD四个完整面板依次展示双模态数据、联合策略正则、独立分解和顺序分解方向。这是两高斯模式的机制示例，可与完整控制任务的回报和部署条件分别对照。

图2 · Dan Qiao et al. · [Paper](https://proceedings.mlr.press/v306/qiao26d.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **奖励粒度与信息依赖。** [s³](https://arxiv.org/abs/2611.08615)在信息聚合任务中，四体团队成功率达到93%，个体奖励配置为13%；在探索任务中，两种奖励的差异证据低于原文采用的显著性门槛。信息需要跨成员汇合时，团队级结果能为共同完成任务提供直接训练信号；任务结构改变后，合适的奖励粒度也值得重新选择。这组实验每配置训练一次、采用六个评价种子，进一步增加训练重复可以观察这种任务依赖的稳定性。

  [DECOR](https://proceedings.mlr.press/v306/chen26gp.html)使用角色裁判，[SELF-REDTEAM](https://proceedings.mlr.press/v306/liu26bn.html)通过攻防分类器提供反馈，呈现了结果奖励、角色反馈与模型能力之间的联系。SELF-REDTEAM的Llama8B在安全改善时，AlpacaEval从24.74变为21.41。固定总token和工具预算，分别改变角色分工、奖励来源与裁判，可以分析协作收益如何伴随能力分配的变化。

  [R-Zero](https://arxiv.org/abs/2508.05004)把训练问题分布变成可学习的交互对象：求解一致性指导挑战器，生成的课程再更新解题器。[VideoChat-M1](https://arxiv.org/abs/2511.19524)围绕共享视频证据训练规划策略，随机通信图与协作奖励提供了分别控制信息流和反馈的接口。固定rollout与裁判预算，改变课程生成、通信边和奖励粒度，可以具体比较这些协作学习机制的收益来源。


[![把规划、证据整理与回答接入团队更新](assets/figures/decor-fig-02.png)](assets/figures/decor-fig-02.png)

**把规划、证据整理与回答接入团队更新。** DECOR框架保留多轮规划与搜索、Filter记忆池、回答合成和多智能体策略更新通路。三个角色共享任务结果并接收角色反馈，可分别追踪搜索轮数、证据预算与奖励权重。

图2 · Ruiqing Chen et al. · [Paper](https://proceedings.mlr.press/v306/chen26gp.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **可行行动与多条路径。** [MotifAgent](https://aclanthology.org/2026.findings-acl.2023/)通过Set-BC学习整组正确连接，让多个装配顺序共同提供监督；中心规则和仲裁评分进一步连接候选与执行。[GT-PMARL](https://aclanthology.org/2026.findings-acl.1920/)先扩展角色—工具候选，再用质量先验和负荷状态组织分配。两项研究都把候选集合、选择接口与后续策略更新拆成可观察的阶段。

  固定候选数量、监督预算与任务信息，比较单一示范、可行集合监督和多样性采样，可以研究有效路径覆盖怎样影响探索。对规则筛选、学习评分和角色选择分别消融，并联合记录完成质量、拒绝率、负荷分布与实际调用成本，能够定位最有价值的协作接口。

[![分叉位置决定比较组的组成](assets/figures/mhgpo-fig-04.png)](assets/figures/mhgpo-fig-04.png)

**分叉位置决定比较组的组成。** Fork-on-first在入口角色扩展轨迹，Round-robin将分叉位置分配给不同角色。结合上文的交互结构比较，可沿分叉位置、组内上下文和采样预算审视信用信号。

图4 · Guanzhong Chen et al. · [Paper](https://aclanthology.org/2026.acl-long.1399/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. 伙伴与泛化：沿覆盖、课程和更新节奏比较

- **伙伴上下文与行为尾部。** [LEICA](https://arxiv.org/abs/2611.22067)把局部历史中的对手机制表征与信用塑形结合，在留出机制上的总体胜率为59.5±3.2，对照MAPPO为34.5±3.0。大规模任务中的自动分区和人工分区分别得到33.9±4.6、45.9±5.1。这组结果把研究重点落在上下文划分上：哪些状态变化属于同一种机制，哪些伙伴行为值得形成单独的适应单元。

  [ROTATE](https://arxiv.org/abs/2505.23686)改变训练伙伴，[UPD](https://proceedings.mlr.press/v306/ruhdorfer26a.html)组织伙伴课程，[ICRL4AHT](https://proceedings.mlr.press/v306/jing26d.html)考察固定未知伙伴下的历史利用。三条路线可以共同研究伙伴覆盖、课程顺序与在线适应的关系。按伙伴、惯例、人数和布局分别留出测试，并记录历史增加后的ego收益，有助于定位泛化来自哪一环；对手持续学习时，则可进一步追踪上下文的更新速度。

  [AHT-HD](https://arxiv.org/abs/2612.08646)从同一人类示范来源构建潜在惯例代理，以自博弈能力和交叉配合差异组织评测伙伴。在固定19维行为统计下，BC与潜在代理联合后，人类到套件的KL由4.13变为2.88；潜在套件还为BC密度最低的一成人类点中87.2%的点提供更高密度。代理的配合能力和覆盖范围因而成为两条可同时测量的轴。

  固定示范来源、代理数量和训练预算，按低密度行为区域分层报告伙伴配合，再加入自博弈能力相近的对照，可以分析策略对哪些惯例适应更好。独立重建编码器与伙伴套件、保存共享游戏配对结果，有助于把伙伴构建变化和策略训练变化分别量化。

- **伙伴参照与合作课程。** [GOAT](https://arxiv.org/abs/2504.15457)先从合作种群学习伙伴VAE，再冻结解码器、训练潜变量对抗器。课程的评分取“伙伴自博弈回报减与当前策略的交叉回报”：伙伴能够共同完成、当前策略配合较弱的区域获得较高权重。这把伙伴来源、课程参照和策略适应连接成了具体的训练机制。

  40位参与者的Overcooked实验中，相对GAMMA的收益在Counter Circuit约3%，在Multi-Strategy Counter约38%；评价从5个训练种子抽取检查点，并随机安排模型顺序。沿着这组结果，可以固定伙伴生成器，分别改变课程目标与自博弈参照，再用留出伙伴和真人合作检验收益；把自博弈、交叉配合与生成器预训练分别计入预算，能够观察课程质量怎样转化为实际适应效率。

- **对手更新与历史利用。** [ShapeLLM](https://arxiv.org/abs/2510.08255)把最近联合动作与跨episode访问统计放进同一提示，对手每个episode学习，shaper则在整段trial后更新。Stag Hunt中，普通学习者配对的双方平均回报为1.30，引入shaper后双方约为3.96。跨回合统计在这里参与的是共同学习轨迹的塑造。

  固定行动标签、提示、交互数量和优化预算，分别改变对手更新频率、trial长度与历史摘要范围，可以观察哪些信息帮助合作稳定下来。进一步保存每次对手更新前后的响应，能够把行动选择、学习变化和长期回报连成可分析的时间链条。

### 3. 世界模型与行动：把想象、风险和执行节奏连起来

- **访问区域与成本校准。** [CA-MAMBA](https://arxiv.org/abs/2610.21319)用想象成本训练策略，再通过真实episode成本校正价格。模型在17/18运行中低估成本；HalfCheetah去通信部署时成本为64.4，阈值为25。这些结果提出了一个具体的校准问题：策略更新后的访问分布、成本误差和通信条件如何共同变化。

  [DisQ](https://arxiv.org/abs/2611.27368)利用Q分歧筛选低回报测试，[Contract Shielding](https://arxiv.org/abs/2612.00538)在给定抽象下认证动作支持集合。预测、压力测试和认证可以围绕同一组高风险状态形成互补评估。可按退化强度、访问频率和失败严重程度分层，检验真实反馈应该优先投向哪些区域，以及这些反馈如何影响后续策略选择。

- **协作想象分布。** [LION](https://arxiv.org/abs/2612.03884)汇合开放团队中可控成员的观测，用短想象轨迹更新策略。在一个SMAC场景中，每100个真实步约生成45,000个想象步；达到POAM最终回报80%使用221k真实步，对照为11.57M。该实验采用伤害等塑形回报，展示了真实交互与想象更新之间的替换关系。

  [DMAWM](https://proceedings.mlr.press/v306/xue26e.html)在潜空间想象，[DiCoDe](https://proceedings.mlr.press/v306/li26b.html)改变训练环境的生成分布。两者把数据覆盖变成了可主动调整的环节：可以围绕稀有伙伴行为、协作转折点和失败状态配置生成预算，再测量留出机制上的收益。真实步数、生成样本、梯度更新与墙钟时间共同描述这种分布设计的代价和效果。

  [SeqWM](https://arxiv.org/abs/2509.13095)把生成预算落到各主体的局部动力学与计划轨迹上：前序成员传递计划，后序成员据此规划。默认规划深度3、512个候选和6次迭代；BottleCap在RTX A6000上单步12.8ms。早停实验以约57.3%的耗时下降换取约5.9%的性能下降，提供了连接模型样本效率与部署规划成本的具体对照。

  [DLM](https://arxiv.org/abs/2604.23557)将离线语言动作的训练信号分为示范匹配、回报和可执行性。分别报告首次生成错误、合法动作偏离、重采样开销与团队回报，可以把语言策略的输出质量连接到实际控制。

- **行动节奏与可逆性。** [MARL2Grid-TR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d9a7358e7778a9c1facbfe53cb26e459-Abstract-Conference.html)的idle规则会接管安全区间中的环境推进：在离散拓扑任务中，它同时改变了学习者获得连续干预的机会。[QUEST](https://arxiv.org/abs/2612.04948)以完整路线作为决策单位，将旅程成本与路线结束后的价值一起学习。两项研究让控制频率、承诺时长和可恢复性成为协作机制的一部分。

  固定模拟时间、策略调用次数和总计算预算，比较逐步决策、固定长度承诺与事件触发，可以观察短期信息收益怎样转化为长期完成率。对可逆动作、带冷却时间的修改和会产生长期绕行的路线分别统计，能够找到适合由启发式推进、局部策略调整或团队联合决策的时间尺度。

### 4. 信息与分工：明确响应者和团队可见范围

- **信息范围与均衡质量。** [Linear MAIL](https://proceedings.mlr.press/v306/viano26a.html)结合交互专家与Nash gap，研究从专家行为恢复均衡的学习过程。[RSPG](https://proceedings.mlr.press/v306/wibault26a.html)在完美信息响应类下评估可利用性，并使用墙钟时间比较优化。在Macroeconomics中，memory屏蔽配置的SPG已接近RSPG，论文将其与当前观察中较充分的聚合信息联系起来。这使观察的信息充分性成为选择记忆结构和响应策略的重要条件。

  [库存自博弈](https://proceedings.mlr.press/v306/kock26a.html)提供了数值单方偏离的另一类评估。沿着这些工作，可以逐步扩展响应者的观察、行动和优化预算，绘制策略面对更强响应者时的表现曲线。训练回报、固定对手胜率与可利用性各自保留，能够呈现学习进展、对手覆盖和均衡质量之间的关系。

  [COMAL](https://arxiv.org/abs/2410.23223)进一步把偏好对齐组织为对称零和博弈，在一段内层训练后移动KL参照。原始博弈的Nash策略、正则子博弈的解与有限对手胜率对应不同的评价对象。将参照更新时间、响应者范围和独立裁判作为实验变量，可以具体研究偏好循环怎样影响最后迭代。

- **奖励聚合与可观测性。** [HetGPS](https://arxiv.org/abs/2506.09434)把一个任务中成员贡献的聚合方式，与多个任务之间的聚合方式分开建模。每个目标取最大成员贡献、跨目标取最小完成度时，团队需要让不同成员覆盖不同目标；奖励结构直接创造了分工需求。任务内采用Schur凹聚合时，同构努力分配也能达到该静态模型的最优值，提供了选择共享策略的结构线索。

  Multi-goal-capture与2v2 Tag实验以9个种子、30M训练帧检验这些奖励组合。观测范围扩大后，共享网络也能借助不同局部输入形成不同行为。比较角色策略时，把奖励聚合、观测信息和参数共享分别作为变量，同时记录个体行为与团队收益，可以定位专业化的实际来源；HetGPS进一步展示了围绕异质收益直接搜索环境参数的路线。

- **团队相对状态与技能。** [IARO](https://arxiv.org/abs/2512.24827)先学习团队Fermat状态及逐特征相对距离，再从图Laplacian特征向量构造共同执行的选项。Overcooked中，多维表示能保留位置、朝向和物品状态的不同对齐方式；下游策略因而获得一组可选择的协作行为。

  在相同预训练与下游预算下，分别改变相对表示维度、选项集合大小和启动投票门槛，联合记录交付量、选项使用频率、同步等待与通信成本，可以定位协作技能的收益来源。把信息共享和共识机制作为明确接口，也方便比较技能库怎样接入不同团队控制器。

### 5. 通信与反馈：将承诺、意图和能力连接到执行

- **承诺与协作规则。** [LMAC](https://proceedings.mlr.press/v306/bae26c.html)用消息重建状态，[SOPS](https://proceedings.mlr.press/v306/deng26n.html)研究可达通信骨架，[Contract Shielding](https://arxiv.org/abs/2612.00538)则在episode开始时公开选择合同，约束各成员后续可用动作。在十体Forklift中，Contract-IPPO回报9.397，对照factorised为0.380，两者均报告零违规。共同合同在这里保留了更多安全动作之间的协作空间。

  这条路线适合具备保守环境抽象、可靠广播和兼容局部策略的任务。值得进一步研究的是合同的粒度与更新频率：粗合同便于认证，细合同可能保留更多行动选择；按事件更新又会改变通信与协调成本。把合同构建、消息送达、任务回报和违规情况一起记录，可以观察不同承诺机制的实际取舍。


[![用状态重建反馈修订通信协议](assets/figures/lmac-fig-03.png)](assets/figures/lmac-fig-03.png)

**用状态重建反馈修订通信协议。** LMAC三面板依次组织环境与观测描述、消息映射协议和按状态重建准则生成的反馈。协议设计发生在离线阶段；执行阶段的消息内容、重建误差与设计调用预算可分别记录。

图3 · Sangjun Bae et al. · [Paper](https://proceedings.mlr.press/v306/bae26c.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **回答改进与能力积累。** [WaltzRL](https://arxiv.org/abs/2510.08240)用执行者修订前后的奖励差训练反馈智能体，让建议内容连接到回答改进；[HILA](https://arxiv.org/abs/2603.07972)进一步将专家轨迹写入参数更新，同一Vanilla推理流程的GSM8K表现由72.76%变为82.11%。前者提供每次反馈的效果接口，后者提供持续学习后的能力接口。

  固定底座、提示、专家与调用预算，分别记录即时修订收益、训练后固定流程表现和反馈触发率，可以研究哪些信息适合当轮使用、哪些信息适合进入长期训练。将反馈模型判定、回答重写和监督更新各自的token与耗时计入预算，也能把协作收益连接到实际使用成本。

- **伙伴意图与执行接口。** [Subteam BN](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e34a8bc77eb5f2006fff49071f6bad32-Abstract-Conference.html)把父节点动作写入子团队的条件策略，以边预算配置直接依赖；[QUEST](https://arxiv.org/abs/2612.04948)把伙伴已经承诺的路线编码为claim map，让搜索主体看见即将被覆盖的区域。QUEST在同一策略与回合上清空该输入，四机器人检查点的F-score下降0.039至0.060，提供了测量意图信息价值的直接接口。

  固定策略权重、消息字节与决策预算，分别测试位置、动作承诺、未来路线和不同延迟，可以分析每类信息怎样改变重复工作与任务完成。进一步按空间相邻、奖励耦合和执行冲突组织子团队，并记录父动作等待时间，有助于把拓扑设计落实到信息收益与协调成本。

### 6. 课程与评价：同时保留任务进展和完整预算

- **题目质量与角色更新。** [MAE](https://aclanthology.org/2026.emnlp-main.1734/)让共享模型同时承担出题、解题与裁判，题目质量筛选维护训练池，角色奖励归一化组织同步更新。其参考题使用方式改变总体表现，格式奖励和题目质量筛选的消融也呈现不同影响。课程内容、反馈质量和参数更新由此形成三个可分别研究的变量。

  固定生成与评价预算，交叉比较参考比例、质量阈值、角色冻结和裁判校准。对相同题目池同时保留内部评分、真值匹配与留出任务结果，再记录题目多样性和角色能力随训练的变化，可以观察课程怎样持续提供有效挑战，并选择适合长期训练的反馈与更新节奏。


[![把出题筛选与角色相对更新接成循环](assets/figures/mae-evolve-fig-02.png)](assets/figures/mae-evolve-fig-02.png)

**把出题筛选与角色相对更新接成循环。** MAE左侧保留出题、解题、裁判和质量筛选后的题目池，右侧展示按角色分别计算优势并同步更新共享模型。参考比例、题目质量与裁判反馈可以形成独立比较轴。

图2 · Yixing Chen et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **联合时序与任务进展。** [ALEM](https://arxiv.org/abs/2606.08340)在相同地图和协作机会下改变参与人数、交接窗口和角色专长效率，分别统计基础进展与协作成就。通信消融、记忆消融和混合团队实验呈现了不同的变化方向，说明协作的评价可以同时沿行动结果、时序配合与可用信息展开。

  固定世界种子、信息披露和总调用预算，交叉改变消息时延、记忆中计划的跨度与角色分配，分别报告Base、Coord和完整成本。对同步、交接和长程建造保留独立曲线，再以相同回放检验语言接口、合法动作提示和符号策略，可以定位最适合通过训练、记忆或通信改善的协作环节。

- **配置覆盖与训练预算。** [HILA](https://arxiv.org/abs/2603.07972)的学习率沿配置类、训练入口与启动脚本形成分层覆盖；[MAE](https://aclanthology.org/2026.emnlp-main.1734/)按任务类型和训练角色重算mini-batch；[ALEM](https://arxiv.org/abs/2606.08340)通过环境数、rollout跨度与主体数形成不同的样本计数。参数继承、角色分组与交互单位共同决定一次协作训练实际使用的预算。

  固定底座、数据和最终优化参数，先比较配置覆盖路径，再按相同环境转移或角色样本预算比较训练日程，同时记录求助、通信与评价种子。保留合并配置及入口重写后的值，可以把学习收益对应到具体信息、更新次数和资源分配，并为角色协作与长期适应提供更清楚的对照。

## Contents

- [信用分配与策略优化](#信用分配与策略优化)
- [策略表示与异质协作](#策略表示与异质协作)
- [伙伴适应、开放团队与持续学习](#伙伴适应开放团队与持续学习)
- [探索与非平稳学习](#探索与非平稳学习)
- [评测基准与统计可靠性](#评测基准与统计可靠性)
- [博弈学习、自博弈与对手建模](#博弈学习自博弈与对手建模)
- [语言智能体协作与角色训练](#语言智能体协作与角色训练)
- [离线学习、生成式策略与世界模型](#离线学习生成式策略与世界模型)
- [鲁棒协作与安全约束](#鲁棒协作与安全约束)
- [通信与信息结构](#通信与信息结构)

## 数据与指标

[任务与指标汇总](docs/benchmarks.md) · [实验条件对照](docs/comparisons.md) · [逐篇实验详解](docs/paper-notes.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

结合任务、输入输出、训练与评测划分、指标和预算阅读各项比较；训练耗时与显存属于资源维度，可与任务表现共同对照。

[![把显存与训练步耗时一起读](assets/figures/mhgpo-fig-06.png)](assets/figures/mhgpo-fig-06.png)

**把显存与训练步耗时一起读。** MHGPO原文同时报告GPU显存占用与训练步耗时，耗时细分为critic、rollout和actor；图中均值覆盖前50个训练步。资源比较结合原文的模型、组大小与任务设置阅读。

图6 · Guanzhong Chen et al. · [Paper](https://aclanthology.org/2026.acl-long.1399/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 代码与数据

[作者实现](docs/implementations.md) · [实现导航](docs/code-map.md) · [实验配置与预算](docs/experiment-configs.md)

## Papers

年月区分首次预印本与会议时间；同一研究的版本与发表信息合并列出。详细实验条件、负例与适用范围见[论文详解](docs/paper-notes.md)。

### 信用分配与策略优化

- **[2026-11][Shapley / Banzhaf Machine] An Axiomatic Framework for Reinforcement Learning in Open Multi-Agent Systems** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148243) · [PDF](https://arxiv.org/pdf/2611.03301) · [Code](https://github.com/hsvgbkhgbv/axiomatic-rl-naht)
  把可控子团队协作与不可控队友适配拆开，比较公理启发的价值塑形和时间差分设计。

- **[2026-11][Networked Average-Reward AC] Finite-Sample Convergence in Networked Average Reward MARL: Decentralization Pitfalls and Entropy Remedies** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/149372) · [PDF](https://arxiv.org/pdf/2611.04072)
  区分梯度驻点、单边稳定与全局最优，分析邻域截断、表示容量和熵强度的共同限制。

- **[2026-11][GWPO] Cooperative Multi-Agent Reinforcement Learning with Submodular Trajectory Rewards** [arXiv] [Paper](https://arxiv.org/abs/2611.04774) · [PDF](https://arxiv.org/pdf/2611.04774)
  把跨时间的次模轨迹收益转为有限记忆的边际奖励规划，量化记忆带来的近似与计算代价。

- **[2026-10][TOCA] Turnover-Orthogonal Credit Assignment for Open-Team Multi-Agent Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2610.02847) · [PDF](https://arxiv.org/pdf/2610.02847)
  区分动作、成员替换和二者交互对团队回报的影响，同时保留回报与归因质量不一致的负例。

- **[2026-10][MIRL-S / MIRL-D] Preference-Guided Cooperation in Multi-Objective Multi-Agent Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2610.35736) · [PDF](https://arxiv.org/pdf/2610.35736)
  保留目标维度的反事实信用，再学习各成员如何加权这些信用以服务固定团队偏好。

- **[2026-07][Submodular MARL] Multi-Agent Reinforcement Learning with Submodular Reward** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26dk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26dk/chen26dk.pdf)
  以单调次模团队奖励和独立动力学，换取按智能体贪心规划的近似与学习保证。

- **[2026-05][MARS] Rethinking Ratio-Based Trust Regions for Policy Optimization in Multi-Agent Reinforcement Learning** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148870) · [PDF](https://arxiv.org/pdf/2605.09212)
  以r+1/r−2对称概率比惩罚替代裁剪，在小概率比附近保留屏障梯度。

- **[2026-04][POW-QMIX] Potentially Optimal Joint Actions Recognition for Cooperative Multi-Agent Reinforcement Learning** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10008896) · [PDF](https://arxiv.org/pdf/2405.08036)
  用潜在最优动作识别器调节值分解训练权重，区分条件理论与实际迭代效果。

- **[2026-04][S²Q] Retaining Suboptimal Actions to Follow Shifting Optima in Multi-Agent Reinforcement Learning** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10009300) · [PDF](https://arxiv.org/pdf/2602.17062) · [Code](https://github.com/hyeon1996/S2Q)
  保留多个高价值次优联合动作，降低最优动作迁移时的信息丢失；训练通信与部署通信分开。

- **[2026-04][COSAC] COSAC: Counterfactual Credit Assignment in Sequential Cooperative Teams** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/150611) · [PDF](https://arxiv.org/pdf/2604.17693)
  以顺序条件优势拆分直接贡献和对下游响应的影响，用批内奖励拟合替代额外环境反事实回放。

- **[2025-10][DecompGAIL] DecompGAIL: Learning Realistic Traffic Behaviors with Decomposed Multi-Agent Generative Adversarial Imitation Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/86fe62e3b315d2578721562d9fd1a433-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.06913v2)
  把交通判别奖励拆为车辆—地图与车辆—邻车两部分，以距离加权社会奖励训练共享策略。

- **[2025-06][FIM] Focusing Influence Mechanism for Multi-Agent Reinforcement Learning** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/155238) · [PDF](https://arxiv.org/pdf/2506.19417)
  把模型反事实影响的持续性和低变化状态维度结合，改善稀疏团队奖励下共同作用的探索。

- **[2017-06][MADDPG] Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments** [NeurIPS 2017] [Paper](https://proceedings.neurips.cc/paper/2017/hash/68a9750337a418a86fe06c1991a1d64c-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2017/file/68a9750337a418a86fe06c1991a1d64c-Paper.pdf) · [Code](https://github.com/openai/maddpg)
  将其他智能体动作纳入训练critic，并以策略集合缓解对单一伙伴或对手的过拟合。

- **[2017-06][VDN] Value-Decomposition Networks For Cooperative Multi-Agent Learning** [arXiv · 经典基础] [Paper](https://arxiv.org/abs/1706.05296) · [PDF](https://arxiv.org/pdf/1706.05296)
  用共享团队奖励端到端学习局部效用之和，使局部贪心选择对应加性联合Q的贪心选择。

- **[2017-05][COMA] Counterfactual Multi-Agent Policy Gradients** [AAAI 2018] [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/11794) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/11794/11653)
  对自身动作求策略加权反事实基线，以中央Q训练局部策略，不需额外反事实环境回放。

### 策略表示与异质协作

- **[2026-07][HPS] HPS: Hyperspherical Parameter Sharing for Efficient Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fu26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fu26k/fu26k.pdf) · [Code](https://github.com/stimulus1594/HPS)
  将共享权重方向与成员特定缩放分离，直接检验梯度冲突发生在方向还是幅度。

- **[2026-07][GTR] Role-Level Inductive Bias for Cross-Task Generalization in Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yao26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yao26i/yao26i.pdf)
  以离散角色与连续角色变化组织实体表示，将跨任务迁移与原任务表现分开评价。

- **[2026-07][Dspic] Towards Complete Multi-Agent Coordination Policy Learning via Denoising Maximum Entropy Optimization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26it.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26it/li26it.pdf) · [Code](https://github.com/tlxxx/Dspic_code)
  用角色条件投影缓解共享策略的干扰，再以扩散最大熵策略提升表达力。

- **[2026-07][MotifAgent] MotifAgent: Learning Molecular Assembly through Multi-Agent Collaboration for Chemical Language Understanding** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.2023/) · [PDF](https://aclanthology.org/2026.findings-acl.2023.pdf)
  把分子片段表示为共享策略主体，用集合式行为克隆、拓扑反馈与MAPPO学习可行连接。

[![从分子片段协商到集中训练](assets/figures/motifagent-fig-01.png)](assets/figures/motifagent-fig-01.png)

**从分子片段协商到集中训练。** MotifAgent将BRICS片段、共享骨干的角色、集中仲裁与MAPPO训练串成分子装配流程；重建和生成分别对应不同的推理用途。

图1 · Jinjia Feng et al. · [Paper](https://aclanthology.org/2026.findings-acl.2023/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07][GT-PMARL] From Individual Excellence to Collective Sustainability: Seeking Strategic Equilibrium in Proactive Multi-Agent Teams** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.1920/) · [PDF](https://aclanthology.org/2026.findings-acl.1920.pdf)
  以PU质量先验组织角色—工具候选，并让角色策略结合任务收益与团队负荷进行分配。


[![把候选扩展与负荷感知分配分层](assets/figures/gt-pmarl-fig-02.png)](assets/figures/gt-pmarl-fig-02.png)

**把候选扩展与负荷感知分配分层。** GT-PMARL上层以质量先验引导Diversity-GRPO候选扩展，下层结合团队状态、效用和Actor-Critic分配候选。图中的均衡目标可结合原文假设阅读，实际评价同时保留任务质量、成员负荷与调用成本。

图2 · Tong Zhang et al. · [Paper](https://aclanthology.org/2026.findings-acl.1920/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-04][Subteam BN] Correlated Policy Optimization in Multi-Agent Subteams** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e34a8bc77eb5f2006fff49071f6bad32-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e34a8bc77eb5f2006fff49071f6bad32-Paper-Conference.pdf)
  用子团队内的贝叶斯网络策略保留动作相关性，再以距离与边预算动态组织协作范围。

- **[2025-06][HetGPS / Reward Curvature] When Is Diversity Rewarded in Cooperative Multi-Agent Learning?** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7d00324144e3158b5824a69f7fa1a0bb-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.09434v4) · [Code](https://github.com/proroklab/HetEnvDesign)
  用任务内和任务间奖励聚合的曲率解释异质分工的收益，并搜索能放大该收益的环境参数。

- **[2021-03][MAPPO / IPPO] The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games** [NeurIPS 2022 · Datasets and Benchmarks] [Paper](https://proceedings.neurips.cc/paper/2022/hash/9c1535a02f0ce079433344e14d910597-Abstract-Datasets_and_Benchmarks.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2022/file/9c1535a02f0ce079433344e14d910597-Paper-Datasets_and_Benchmarks.pdf) · [Code](https://github.com/marlbenchmark/on-policy)
  用充分调优的PPO建立合作MARL强基线，并分析训练配置对比较结论的影响。

- **[2018-07][QMIX] QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning** [ICML 2018] [Paper](https://proceedings.mlr.press/v80/rashid18a.html) · [PDF](https://proceedings.mlr.press/v80/rashid18a/rashid18a.pdf)
  以单调混合网络连接个体动作效用和联合价值，使集中训练后的贪心动作可分散选择。


[![将单调混合网络与局部效用连接起来](assets/figures/qmix-fig-02.png)](assets/figures/qmix-fig-02.png)

**将单调混合网络与局部效用连接起来。** QMIX三面板完整保留状态条件超网络、混合网络与循环主体网络。红蓝网络分别承担权重生成和效用混合，可沿集中训练信息与局部执行输入比较架构。

图2 · Tabish Rashid et al. · [Paper](https://proceedings.mlr.press/v80/rashid18a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 伙伴适应、开放团队与持续学习

- **[2026-12][LION] Learning over Imagined Observations for N-Agent Ad Hoc Teamwork** [arXiv] [Paper](https://arxiv.org/abs/2612.03884) · [PDF](https://arxiv.org/pdf/2612.03884)
  只用受控子团队轨迹学习世界模型，把不可控队友边缘化进动力学，在想象中训练协作策略。

- **[2026-12][AHT-HD] Ad-Hoc Teamwork from Human Demonstrations** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148597) · [PDF](https://arxiv.org/pdf/2612.08646v1) · [Code](https://github.com/bold-lab-ai/aht-hd)
  从无惯例标签的人类示范学习潜在伙伴，结合自博弈与交叉配合搜索，审计代理伙伴族的行为覆盖。

- **[2026-11][SALT] A Separation Principle for Cooperative Multi-Agent Reinforcement Learning** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/149847) · [PDF](https://arxiv.org/pdf/2611.09644) · [Code](https://github.com/lucia-pezzetti/SALT)
  将同质群体的目标分配与单体目标条件控制分开，以最优传输连接两者。

- **[2026-11][LEICA] Addressing Exogenous Variability in Cooperative Multi-Agent Reinforcement Learning** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/149019) · [PDF](https://arxiv.org/pdf/2611.22067)
  区分本步动作响应状态与延迟环境响应，用模型敏感度引导跨外生机制的合作。

- **[2026-10][Simulator Collapse / Co-Training] One Frozen Simulator Is Not Enough: Simulator Collapse in Multi-Agent RL** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.790/) · [PDF](https://aclanthology.org/2026.emnlp-main.790.pdf) · [Code](https://github.com/CHATS-lab/scope_usim)
  检验固定模拟器训练的模式利用与伙伴泛化，用多样采样及共同训练对照。

- **[2026-10][SpecMAGIC] SpecMAGIC: Specification-Guided Multi-Task Generalization in Multi-Agent Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2610.30443) · [PDF](https://arxiv.org/pdf/2610.30443)
  用规格分解与测试时集中规划组合已学reach-avoid技能，测未见逻辑任务和团队规模。

- **[2026-10][Joint-history Critics] Centralized Critics for N-Agent Ad Hoc Teamwork** [arXiv] [Paper](https://arxiv.org/abs/2610.34799) · [PDF](https://arxiv.org/pdf/2610.34799)
  比较Critic能否看不可控队友历史，明确联合信息降低优势方差所需的协方差条件。

- **[2026-09][MT Oryx / Sable] Out-of-Distribution Generalisation with Sequence Models in Offline Multi-Agent Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2609.03667) · [PDF](https://arxiv.org/pdf/2609.03667)
  实证分离任务多样性、转移条数和模型规模对离线团队域外泛化的作用。

- **[2026-08][SubMAPL] Submodular Policy Learning for Distributed Task Allocation in Open Multi-Agent Systems** [arXiv] [Paper](https://arxiv.org/abs/2608.14390) · [PDF](https://arxiv.org/pdf/2608.14390)
  用与每体恰选一个动作一致的分区多线性扩展，构造边际反馈和KL镜像更新以适应成员进出。

- **[2026-07][COMAD] Offline Multi-agent Continual Cooperation via Skill Partition and Reuse** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xiao26v.html) · [PDF](https://arxiv.org/pdf/2606.25389) · [Code](https://github.com/yuchen2003/comad-icml26)
  区分技能库扩展与真正可复用性，用任务头隔离和状态密度门控处理连续离线协作。

- **[2026-07][ACC-MARL] Automata-Conditioned Cooperative Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yalcinkaya26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yalcinkaya26a/yalcinkaya26a.pdf) · [Code](https://github.com/rad-dfa/acc-marl)
  把可推进的DFA任务编码为策略条件，研究未见任务结构和智能体任务指派。

- **[2026-07][ICRL4AHT] Benchmarking the Limits of In-Context Reinforcement Learning for Ad-Hoc Teamwork** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jing26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jing26d/jing26d.pdf) · [Code](https://github.com/AHT-Hub/ICRL4AHT)
  将未见伙伴与未见布局拆成两条轨道，检验更多历史能否真正产生局内适应。

- **[2026-07][CooT] CooT: Learning to Coordinate In-Context with Coordination Transformers** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26ag.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ag/wang26ag.pdf)
  把历史交互映射为伙伴特定响应，检验跨回合上下文而非在线梯度更新。

- **[2026-07][MEAL] MEAL: A Benchmark for Continual Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/tomilin26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tomilin26a/tomilin26a.pdf) · [Code](https://github.com/TTomilin/MEAL)
  把布局变化与合作伙伴变化放入持续学习序列，同时测遗忘、迁移和协作分工。


[![联读前向迁移与遗忘](assets/figures/meal-fig-04.png)](assets/figures/meal-fig-04.png)

**联读前向迁移与遗忘。** MEAL图4在Level 1上将前向迁移与遗忘作为两个坐标，保留方法标签和坐标方向。原协议每任务训练10⁸环境步，训练和评测均提供任务身份；方法比较采用五个种子，需结合任务序列与平均表现共同阅读。

图4 · Tristan Tomilin et al. · [Paper](https://proceedings.mlr.press/v306/tomilin26a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07][TABX] TABX: A High-Throughput Sandbox Battle Simulator for Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lee26az.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26az/lee26az.pdf) · [Code](https://github.com/ku-dmlab/TABX)
  以可参数化战斗模拟器隔离部分可观测性、稀疏探索和环境迁移，检验中央critic何时有用。

- **[2026-07][UPD / JUPD] Unsupervised Partner Design Enables Robust Ad-hoc Teamwork** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ruhdorfer26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ruhdorfer26a/ruhdorfer26a.pdf)
  在线混合ego与有持续动作偏好的随机策略，按回报变异挑选伙伴，并可联合挑选环境关卡。

- **[2026-05][MA VIC] Robust Instruction Compliance in Cooperative Multi-Agent Reinforcement Learning** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148746) · [PDF](https://arxiv.org/pdf/2605.12655)
  在指令中断宏动作时取消新语境bootstrap并恢复旧指令续接价值，减少跨指令目标干扰。

- **[2026-05][MIX] Generalized Intention Modeling in Multi-Agent Reinforcement Learning** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/151588) · [PDF](https://arxiv.org/pdf/2605.31318)
  分别编码对手动作、观测、未来状态与自身未来回报，再由策略训练的逐特征软门控选择意图信息。

- **[2026-04][STAIRS-Former] STAIRS-Former: Spatio-Temporal Attention with Interleaved Recursive Structure Transformer for Offline Multi-task Multi-agent Reinforcement Learning** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10010923) · [PDF](https://arxiv.org/pdf/2603.11691) · [Code](https://github.com/Jiwonjeon9603/Stairs-Former)
  将递归空间注意力、双时间尺度记忆与实体丢弃结合，用于离线多任务团队规模迁移。

- **[2026-02][SRPO] Training Generalizable Collaborative Agents via Strategic Risk Aversion** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/151685) · [PDF](https://arxiv.org/pdf/2602.21515)
  在搭便车与伙伴变化下引入战略风险厌恶，区分共同收益改善和个人成本增加。

- **[2025-05][ROTATE] ROTATE: Regret-driven Open-ended Training for Ad Hoc Teamwork** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/150582) · [PDF](https://arxiv.org/pdf/2505.23686) · [Code](https://github.com/carolinewang01/rotate)
  生成既暴露ego弱点又保持合作能力的伙伴，以逐状态regret减少无条件合作或报复性约定。

- **[2025-04][GOAT] Improving Human-AI Coordination through Online Adversarial Training and Generative Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b837547467ea02deebdc9677d7f5a0be-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2504.15457v4) · [Code](https://github.com/pareshrchaudhary/goat_overcooked)
  在冻结的合作伙伴VAE中训练潜变量对抗器，以伙伴自博弈与交叉配合的回报差构造在线课程。

### 探索与非平稳学习

- **[2026-11][EFXPLORER] Cooperative Multi-Agent Reinforcement Learning via Epigraph-Form Guided Exploration** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/153701) · [PDF](https://arxiv.org/pdf/2611.07066)
  以任务不退化参照约束探索预算，比较逐步瓶颈更新与固定混合内外奖励。

- **[2026-11][DisQ] Testing for Coordination Failures in Cooperative Multi-Agent Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2611.27368) · [PDF](https://arxiv.org/pdf/2611.27368)
  用初始状态下各成员最大Q值分歧，筛选更可能暴露低回报的测试用例。

- **[2026-10][CA-MAMBA] Constrained Multi-Agent Reinforcement Learning in Imagination** [arXiv] [Paper](https://arxiv.org/abs/2610.21319) · [PDF](https://arxiv.org/pdf/2610.21319)
  在通信耦合世界模型中学习成本，再用真实episode成本调节想象中的策略更新。

- **[2026-10][TANDEM] TANDEM: Balancing Centralized and Decentralized Critics to Address the Information Gap in Complex Multi-Agent Environments** [arXiv] [Paper](https://arxiv.org/abs/2610.37592) · [PDF](https://arxiv.org/pdf/2610.37592)
  同一critic分别读全局与遮蔽局部状态，按优势符号冲突门控训练信号。

- **[2026-07][DiCoDe] Scaling Multi-Agent Environment Co-Design with Diffusion Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26b/li26b.pdf) · [Code](https://github.com/MarkHaoxiang/diffusion-co-design)
  联合设计环境与策略，以投影扩散生成可行环境，并将策略critic蒸馏为环境回报引导。

- **[2026-02][H-MARFE] The Horizon Threshold in Cooperative Multi-Agent Reward-Free Exploration** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/149477) · [PDF](https://arxiv.org/pdf/2602.01453)
  刻画并行无奖励探索的阶段数与采样代理数量权衡，避免把采样副本误当相互作用团队成员。

- **[2025-12][IARO] Inter-Agent Relative Representations for Multi-Agent Option Discovery** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2c2d793d451901754ece90b2baa6a301-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2512.24827v3) · [Code](https://github.com/raulsteleac/IARO)
  学习围绕团队Fermat状态的多维相对表示，以图Laplacian特征向量发现共同执行的协作选项。

- **[2025-09][Independent CRL] Self-Supervised Goal-Reaching Results in Multi-Agent Cooperation and Exploration** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148922) · [PDF](https://arxiv.org/pdf/2509.10656) · [Code](https://github.com/Chirayu-N/gc-marl)
  利用单体观测动作与未来共同目标的对比学习，从失败轨迹中学习稀疏奖励协作。

### 评测基准与统计可靠性

- **[2026-07][Decrypto] The Decrypto Benchmark for Multi-Agent Reasoning and Theory of Mind** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lupu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lupu26a/lupu26a.pdf) · [Code](https://github.com/facebookresearch/decrypto)
  以编码者、解码者和拦截者的开放词义游戏测量协作、竞争与伙伴信念建模。

- **[2026-06][ALEM] Benchmarking Open-Ended Multi-Agent Coordination in Language Agents** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/139589) · [PDF](https://arxiv.org/pdf/2606.08340) · [Code](https://github.com/alem-world/alem-env)
  在程序生成的长时生存世界中调节同步、交接和角色专长要求，分别评价基础任务、协作成就与接口资源。

- **[2026-04][SocialJax] SocialJax: An Evaluation Suite for Multi-agent Reinforcement Learning in Sequential Social Dilemmas** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10009567) · [PDF](https://arxiv.org/pdf/2503.14576) · [Code](https://github.com/cooperativex/SocialJax)
  用GPU并行社会困境环境，分别量化总回报与清理、赠予、公共资源保留等合作行为。

- **[2026-04][MARL2Grid-TR] MARL2Grid-TR: A Multi-Agent RL Benchmark in Power Grid Operations** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d9a7358e7778a9c1facbfe53cb26e459-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/d9a7358e7778a9c1facbfe53cb26e459-Paper-Conference.pdf)
  在输电网拓扑重构与再调度任务中联合配置控制分区、可观测性、专家空闲启发式和系统安全成本。

### 博弈学习、自博弈与对手建模

- **[2026-07][PANDA] Bilevel Optimization over Saddle Points of Zero-Sum Markov Games** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zheng26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26d/zheng26d.pdf)
  将下层零和博弈均衡约束转为NI惩罚，显式列出驻点精度和样本成本。

- **[2026-07][Way-SE / Way-SE-2S] Decentralized Bandits without Global Clock for Dynamic Matching Market** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/gao26ak.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gao26ak/gao26ak.pdf)
  以局部时钟和隐式碰撞协调匹配探索，分开处理只到达和双边进出。

- **[2026-07][Competitive Newsvendor PPO] Deep Reinforcement Learning Finds Bayes-Nash Equilibrium in Competitive Newsvendor Problems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kock26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kock26a/kock26a.pdf)
  用单方偏离收益核对独立RL的均衡行为，区分博弈单调性和PPO收敛证据。

- **[2026-07][Average-Reward Robust MGs] Distributionally Robust Markov Games with Average Reward** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/roch26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/roch26b/roch26b.pdf)
  区分鲁棒平均回报博弈的均衡存在性、Nash迭代收敛与平滑TD驻点。

- **[2026-07][Epoch Optimistic MLE for POMGs] Minimax-Optimal Policy Regret in Partially Observable Markov Games** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/arora26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/arora26b/arora26b.pdf)
  把对手随策略响应的部分可观测博弈写成policy regret，并显式计入切换预热成本。

- **[2026-07][Linear MAIL / DQN-Explore-BC] Multi-agent imitation learning with function approximation: linear Markov games and beyond** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/viano26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/viano26a/viano26a.pdf) · [Code](https://github.com/tfreihaut/Multi-agent-imitation-learning-with-function-approximation-linear-Markov-games-and-beyond)
  将模仿均衡的覆盖条件移到特征空间，并用交互式专家查询缓解离线覆盖不足。

- **[2026-07][Risk-Averse AC] Provably Convergent Actor-Critic for MARL through Risk-aversion** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26ei.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26ei/zhang26ei.pdf)
  通过风险厌恶与有界理性正则改变均衡目标，以快actor/慢critic迭代学习风险厌恶量化响应均衡。

- **[2026-07][RSPG / MFAX] Recurrent Structural Policy Gradient for Partially Observable Mean Field Games** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wibault26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wibault26a/wibault26a.pdf)
  利用已知个体动力学降低均值场梯度方差，用共享公共历史处理部分可观测性。

- **[2026-07][Strat-Reasoner] Strat-Reasoner: Reinforcing Strategic Reasoning of LLMs in Multi-Agent Games** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/he26u.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26u/he26u.pdf) · [Code](https://github.com/ydhe1012/Strat-Reasoner)
  用对手推理对齐和角色内回报优势训练战略推理，保留先后手与固定对手边界。

- **[2026-07][Preference Stability] What Preferences Can—and Cannot—Predict in Multi-Agent Online Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/abbadi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/abbadi26a/abbadi26a.pdf)
  刻画偏好图何时足以预测正则学习的稳定集，并给出只看序关系会失效的反例。

- **[2026-04][SPIRAL] SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10011289) · [PDF](https://arxiv.org/pdf/2506.24119)
  以同一模型扮演零和语言游戏两方，按游戏和角色维护回报基线，观察推理迁移及思考坍缩。

- **[2026-04][f-MORNA-VI] Sample-Efficient Distributionally Robust Multi-Agent Reinforcement Learning via Online Interaction** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10008076) · [PDF](https://arxiv.org/pdf/2508.02948)
  研究仅靠名义环境在线交互学习鲁棒均衡的难度，明确支持集偏移与联合动作维数代价。

- **[2026-04][MARSHAL] MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10010522) · [PDF](https://arxiv.org/pdf/2510.15414)
  以角色内的turn-level reward-to-go替代整局统一优势，比较竞争与合作游戏训练的迁移。

- **[2025-10][ShapeLLM] Opponent Shaping in LLM Agents** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0f705a932553c08ebf0d1bc520b7cbc6-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0f705a932553c08ebf0d1bc520b7cbc6-Paper-Conference.pdf) · [Code](https://github.com/martaemili/shape-llm)
  用结构化行动统计跨越对手多次PPO更新，让语言策略学习影响后续交互轨迹。

- **[2025-09][Vision-Zero] Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25541v2) · [Code](https://github.com/wangqinsi1/Vision-Zero)
  在看图平民与空白图间谍的信息不对称游戏中交替训练线索生成和身份识别策略。

- **[2024-10][COMAL] COMAL: A Convergent Meta-Algorithm for Aligning LLMs with General Preferences** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5447eef63ec8544bd3a06a9d36efec6b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2410.23223v2) · [Code](https://github.com/yale-nlp/COMAL)
  以移动KL参照的正则零和子博弈组织偏好自博弈，连接稳定更新与原始偏好博弈的最后迭代。

### 语言智能体协作与角色训练

- **[2026-11][s³] s$^3$: Simple Scaling of Swarms via Cooperative Multi-agent RL** [arXiv] [Paper](https://arxiv.org/abs/2611.08615) · [PDF](https://arxiv.org/pdf/2611.08615)
  以团队为GRPO比较单位，训练异步语言智能体主动共享信息和分配搜索。

- **[2026-10][CREW] Assembling the CREW: A Collaborative Multi-agent Reinforcement Learning Framework for Automated Related Work Generation** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2052/) · [PDF](https://aclanthology.org/2026.emnlp-main.2052.pdf)
  以共享IPPO离散控制器选择检索、传播、撰写和批评，量化架构与学习策略的各自增量。

- **[2026-07][SELF-REDTEAM] Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf) · [Code](https://github.com/mickelliu/selfplay-redteaming)
  共享语言模型在线轮换攻防角色，同时控制不当回答与良性请求过拒。

- **[2026-07][DECOR] DECOR: Learning to Decompose and Collaborate in Deep Search via Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26gp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gp/chen26gp.pdf)
  共享模型按规划、过滤、回答三个角色训练，用团队结果和角色反馈分配奖励。

- **[2026-07][HiMAP-Travel] HiMAP-Travel: Hierarchical Multi-Agent Planning for Long-Horizon Constrained Travel** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/bui26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bui26b/bui26b.pdf)
  共享角色策略与事务式全局状态结合，分开处理并行资源冲突与行程可行性。

- **[2026-07][MARCH] MARCH: Multi-Agent Reinforced Check for Hallucination** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1828/) · [PDF](https://aclanthology.org/2026.acl-long.1828.pdf) · [Code](https://github.com/Qwen-Applications/MARCH)
  让盲检者只看证据回答原子问题，以共享策略同时训练生成与核查。

- **[2026-07][MARS-SQL] MARS-SQL: A Multi-Agent Reinforcement Learning Framework For Text-To-SQL** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26dh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dh/yang26dh.pdf) · [Code](https://github.com/YangHaolin0526/MARS-SQL)
  把Schema定位、交互式SQL生成与候选验证分开训练，并单列多代理的推理成本。

- **[2026-07][MARS²] MARS2: Scaling Multi-Agent Tree Search via Reinforcement Learning for Code Generation** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1538/) · [PDF](https://aclanthology.org/2026.acl-long.1538.pdf) · [Code](https://github.com/TsinghuaC3I/MARTI)
  将多策略训练嵌入共享代码搜索树，区分节点奖励、训练采样和部署搜索预算。

- **[2026-07][Mixture-of-Minds] Mixture-of-Minds: Multi-Agent Reinforcement Learning for Table Understanding** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.112/) · [PDF](https://aclanthology.org/2026.acl-long.112.pdf) · [Code](https://github.com/Tonyzhou98/mixture-of-minds)
  将表格规划、代码与回答分角色训练，分开报告工作流增量与额外搜索增量。

- **[2026-07][Salus] Salus: Strategic Diagnostic Testing for Complex Diagnosis via Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/gao26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gao26c/gao26c.pdf) · [Code](https://github.com/ShuohaoGao/ICML-Salus)
  区分诊断推理与停止决策，以角色奖励训练共享模型，考察提前终止与证据不足。

- **[2026-07][TeamTR] TeamTR: Trust-Region Fine-Tuning for Multi-Agent LLM Coordination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xie26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26o/xie26o.pdf) · [Code](https://github.com/Yydc/TeamTR)
  按中间团队重新采样并约束单角色更新，区分可证明下界与日志中的训练诊断代理。

- **[2026-07][MHGPO] End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1399/) · [PDF](https://aclanthology.org/2026.acl-long.1399.pdf)
  共享语言模型承担查询改写、文档选择和回答角色，用跨轨迹群组归一化与下游奖励回传联合训练。

- **[2026-07][CoRAG] Rethinking Retrieval-Augmented Generation as a Cooperative Decision-Making Problem** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.2157/) · [PDF](https://aclanthology.org/2026.findings-acl.2157.pdf) · [Code](https://github.com/CoderrrSong/CoRAG)
  把重排与生成共同接到回答成功奖励，分别更新文档排序代理与语言生成策略。


[![交叉替换排序器与生成器观察配合](assets/figures/corag-cooperative-fig-03.png)](assets/figures/corag-cooperative-fig-03.png)

**交叉替换排序器与生成器观察配合。** CoRAG在Top-3条件下交叉组合BGE/CoRAG重排器与三种生成器，完整保留PopQA与NQ双面板。固定文档数后可同时观察单角色替换和配对训练的回答准确率。

图3 · Lichang Song et al. · [Paper](https://aclanthology.org/2026.findings-acl.2157/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-05][MetaAgent-X] MetaAgent-X : Breaking the Ceiling of Automatic Multi-Agent Systems via End-to-End Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2605.14212) · [PDF](https://arxiv.org/pdf/2605.14212) · [Code](https://github.com/pettingllms-ai/PettingLLMs)
  同时训练系统设计者与执行者，分层重复执行估计设计收益，检查角色共享与交替更新的作用。

- **[2026-04][Stronger-MAS / AT-GRPO] Stronger-MAS: Multi-Agent Reinforcement Learning for Collaborative LLMs** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10010282) · [PDF](https://arxiv.org/pdf/2510.11062) · [Code](https://github.com/pettingllms-ai/PettingLLMs)
  相同角色、轮次与上下文内形成候选组，比较共享参数与按角色分离训练。

- **[2026-04][MARTI] MARTI: A Framework for Multi-Agent LLM Systems Reinforced Training and Inference** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e045c55a71fb4fc04d9a20579415247d-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e045c55a71fb4fc04d9a20579415247d-Paper-Conference.pdf) · [Code](https://github.com/TsinghuaC3I/MARTI)
  把集中交互、按主体奖励分配和分布式策略更新连接成可配置的多模型强化训练框架。

- **[2026-03][HILA] Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2603.07972v1) · [Code](https://github.com/USC-Melady/HILA)
  共享元策略在采纳同行、重新生成与外部求助间选择，结合组相对策略更新和专家轨迹监督。

- **[2025-11][VideoChat-M1] VideoChat-M1: Collaborative Policy Planning for Video Understanding via Multi-Agent Reinforcement Learning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.pdf)
  通过共享记忆交换工具计划和视频线索，用多策略GRPO及随机通信图训练可修改的协作取证过程。

- **[2025-10][CoMAS] CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.08529v2) · [Code](https://github.com/xxyQwQ/CoMAS)
  将求解、批评和评分作为可轮换的交互角色，以互补奖励分别强化各主体策略。

- **[2025-10][WaltzRL] The Alignment Waltz: Jointly Training Agents to Collaborate for Safety** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/959949414ae90b62f756d721c2c801dc-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/959949414ae90b62f756d721c2c801dc-Paper-Conference.pdf)
  联合训练对话与反馈智能体，用修订前后的回答奖励差指导反馈，并学习何时启动回答修订。

- **[2025-10][MAE] Multi-Agent Evolve: LLM Self-Improve through Co-evolution** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [PDF](https://aclanthology.org/2026.emnlp-main.1734.pdf) · [Code](https://github.com/ulab-uiuc/Multi-agent-evolve)
  共享模型承担出题、解题与裁判角色，按角色归一化奖励并同步更新，用题目质量筛选维护自举课程。

- **[2025-08][R-Zero] R-Zero: Self-Evolving Reasoning LLM from Zero Data** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d49b9aacebda61051166335af6fd3061-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2508.05004v4) · [Code](https://github.com/Chengsong-Huang/R-Zero)
  交替强化挑战器和解题器，以求解一致性塑造问题课程，连接多策略共演化与伪标签质量。

- **[2025-05][MMedAgent-RL] MMedAgent-RL: Optimizing Multi-Agent Collaboration for Multimodal Medical Reasoning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/83e25d16305255ae61e2cfb34639e177-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.00555v3)
  分别强化分诊与最终决策策略，以专家答案的可靠性构造课程并调节决策策略熵。

### 离线学习、生成式策略与世界模型

- **[2026-10][SCOUT] Test-time Multi-agent Coordination by Decomposed Value Gradient Flow** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/153940) · [PDF](https://arxiv.org/pdf/2610.02554) · [Code](https://github.com/DongsuLeeTech/scout)
  保持行为流模型独立训练，在执行时用分解价值梯度移动动作粒子并择优。

- **[2026-10][MPIL World Model] Bayesian Offline Multi-Agent Reinforcement Learning with Latent World Models** [arXiv] [Paper](https://arxiv.org/abs/2610.39576) · [PDF](https://arxiv.org/pdf/2610.39576)
  从局部历史学习潜状态，以固定验证分布上的NLL变化监测世界模型，再在后验模型中训练策略。

- **[2026-10][MoSDOT] Multi-Agent Coordination via Support-Preserving Distillation** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/152690) · [PDF](https://arxiv.org/pdf/2610.10087) · [Code](https://github.com/alex6095/mosdot)
  用半离散最优传输将源噪声分配给联合行动模式，再蒸馏为局部一步策略，并单独评价执行期共享随机信号。

- **[2026-08][Physics-informed Traffic WM] Offline Multi-Agent Reinforcement Learning with a Physics-Informed World Model for Cooperative Mixed Traffic Control** [arXiv] [Paper](https://arxiv.org/abs/2608.17739) · [PDF](https://arxiv.org/pdf/2608.17739)
  以交通守恒先验重建可解释状态，用集成不确定性惩罚和截断离线想象，分开看预测误差与交通收益。

- **[2026-07][D²TR] Decentralized and Disentangled Task–Role Representation Learning for Generalizable Offline Multi-Agent Meta Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yuan26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yuan26m/yuan26m.pdf) · [Code](https://github.com/ApocalypseX/D2TR_ICML26)
  将任务目标与跨任务角色分开编码，离线蒸馏全局任务信息以支持局部上下文适应。

- **[2026-07][OMAD] Diffusing to Coordinate: Efficient Online Multi-Agent Diffusion Policies** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26jv.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jv/li26jv.pdf) · [Code](https://github.com/lizr16/OMAD)
  把去中心化扩散策略引入在线off-policy MARL，以熵下界和联合分布critic协同更新。

- **[2026-07][DMAWM] Learning Disentangled Multi-Agent World Model for Decentralized Control** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xue26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xue26e/xue26e.pdf) · [Code](https://github.com/DiXue98/DMAWM)
  以局部agent模块和共享环境模型学习潜空间策略，控制想象与分散执行之间的信息错配。

- **[2026-07][OMSD] Offline Multi-Agent Reinforcement Learning via Sequential Score Decomposition** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qiao26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiao26d/qiao26d.pdf) · [Code](https://github.com/qiaodan-cuhk/OMSD)
  用前缀动作条件分解行为分布的score，在训练中协调局部策略的更新方向。


[![把条件分数模型接到联合价值梯度](assets/figures/omsd-fig-03.png)](assets/figures/omsd-fig-03.png)

**把条件分数模型接到联合价值梯度。** OMSD上排保留逐主体条件扩散分数模型训练，下排把分数正则与联合Q梯度接到策略更新。顺序条件用于训练期协调，执行仍采用分散策略，比较时可分别登记训练依赖与部署输入。

图3 · Dan Qiao et al. · [Paper](https://proceedings.mlr.press/v306/qiao26d.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07][ROSE / SOS-MD] Offline Two-Player Zero-Sum Markov Games with KL Regularization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26gk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gk/chen26gk.pdf)
  用参考策略KL正则分析离线零和博弈，分离统计误差和近似均衡求解误差。

- **[2026-05][CoFlow] CoFlow: Coordinated Few-Step Flow for Offline Multi-Agent Decision Making** [arXiv] [Paper](https://arxiv.org/abs/2605.01457) · [PDF](https://arxiv.org/pdf/2605.01457)
  以联合速度注意力保留代理耦合，用有限差分一致性训练减少生成步数，并分开集中与分散执行。

- **[2026-04][MAC-Flow] Multi-agent Coordination via Flow Matching** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10011753) · [PDF](https://arxiv.org/pdf/2511.05005)
  先学习联合行为flow，再蒸馏局部单步策略，量化相关性表达与执行速度的取舍。

- **[2026-04][CODA] CODA: Coordination via On-Policy Diffusion for Multi-Agent Offline Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2604.23308) · [PDF](https://arxiv.org/pdf/2604.23308)
  将联合轨迹增广随当前策略变化，明确策略倾斜分布并非真实on-policy数据。

- **[2026-04][DLM] DLM: Unified Decision Language Model for Offline Multi-Agent Sequential Decision Making** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26v.html) · [PDF](https://arxiv.org/pdf/2604.23557v1)
  将多智能体离线轨迹转成观测—动作对话，以SFT和基于离线回报、可执行性的GRPO训练统一决策模型。

- **[2025-09][SeqWM] Empowering Multi-Robot Cooperation via Sequential World Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/16415eed5a0a121bfce79924db05d3fe-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.13095v3) · [Code](https://github.com/zhaozijie2022/seqwm)
  将各主体的局部世界模型与MPPI规划按顺序连接，通过预测轨迹传递行动意图。

### 鲁棒协作与安全约束

- **[2026-07][Oversight Game] The Oversight Game: Learning to Cooperatively Balance an AI Agent’s Safety and Autonomy** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/overman26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/overman26b/overman26b.pdf)
  把请求与监督建成双策略博弈，以明确的结构假设分析自主性和监督负担。

- **[2026-07][Resilient Service MARL] Secure Multi-agent Reinforcement Learning for Service Systems with Affinity and Byzantine Nodes: Stability Analysis and Protection Design** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jiang26u.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26u/jiang26u.pdf)
  将抗恶意参数聚合与保证队列稳定的共同随机策略切换分开设计，处理带任务–服务器亲和性的服务系统。

- **[2026-07][MARTA] Learning Robust Multi-Agent Policies via Selective Adversarial Fault Induction** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/mguni26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mguni26a/mguni26a.pdf)
  学习故障发生时机及受影响主体，以可控故障压力训练协作容错。

- **[2026-07][HyPOLE] HyPOLE: Hyperproperty-Guided Multi-Agent Reinforcement Learning under Partial Observation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/rafieioskouei26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/rafieioskouei26a/rafieioskouei26a.pdf)
  用跨轨迹时序规范表达成员依赖，Skolem化后将规范鲁棒度作为MARL训练反馈。

- **[2026-07][BHEA / BHEA-AT] Budget-Efficient Attacks and Robustness Training for Cooperative MARL** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jiang26ba.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ba/jiang26ba.pdf) · [Code](https://github.com/ji6ng/BHEA)
  把攻击时机、受害成员及替换动作分层学习，并以历史攻击器池交替训练稳健团队。

- **[2026-07][AdvEvo-MARL] AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf) · [Code](https://github.com/PzySeere/AdvEvo-MARL)
  联合训练不同骨干的攻击者与任务防守者，把最终输出安全和中间传播分开评估。

- **[2026-06][BARD-MARL] BARD-MARL: Byzantine-Agent Detection for Learned Communication in Multi-Agent Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2606.20701) · [PDF](https://arxiv.org/pdf/2606.20701)
  把行为策略图异常与通信mask的贝叶斯统计结合，区分诊断异常成员与切断通信后的控制效果。

- **[2026-05][StateAug-Consensus] Scalable Constrained Multi-Agent Reinforcement Learning via State Augmentation and Consensus for Separable Dynamics** [arXiv] [Paper](https://arxiv.org/abs/2605.30461) · [PDF](https://arxiv.org/pdf/2605.30461)
  在独立动力学条件下分别训练乘子条件策略，执行时用邻居间标量乘子共识协调全局平均资源约束。

- **[2026-04][BATPAL] Bayesian Robust Cooperative Multi-Agent Reinforcement Learning Against Unknown Adversaries** [ICLR 2026] [Paper](https://iclr.cc/virtual/2026/poster/10010539) · [PDF](https://people.kth.se/~gyuri/Pub/KazariD_Robust_cMARL_multiType_ICLR2026.pdf)
  按相对参考策略的攻击严重度划分对手，联合学习类型信念和防御策略，覆盖非最坏情形攻击。

### 通信与信息结构

- **[2026-12][QUEST] QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148917) · [PDF](https://arxiv.org/pdf/2612.04948v1)
  以共享后验和伙伴承诺路线构成claim map，训练异步图Q策略评估每段搜索路线之后的团队状态。

- **[2026-11][Contract Shielding] Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning** [arXiv] [Paper](https://arxiv.org/abs/2612.00538) · [PDF](https://arxiv.org/pdf/2612.00538) · [Code](https://github.com/nightly/contract-shielding)
  对通信和物理动作同时合成局部shield，以可验证承诺减少保守屏蔽造成的回报损失。

- **[2026-07][LMAC] LLM-Guided Communication for Cooperative Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/bae26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bae26c/bae26c.pdf) · [Code](https://github.com/SaaangJun/LMAC)
  离线用状态重建反馈改写通信代码，再以可靠性预测和状态重建训练通信表示。


[![让消息表示接入状态重建与价值混合](assets/figures/lmac-fig-05.png)](assets/figures/lmac-fig-05.png)

**让消息表示接入状态重建与价值混合。** LMAC将通信协议、编码器、状态解码器、循环重建路径与QMIX式价值混合放在同一框架中。局部输入和跨体消息共同定义执行信息条件，可与全状态训练参照并列阅读。

图5 · Sangjun Bae et al. · [Paper](https://proceedings.mlr.press/v306/bae26c.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07][SOPS] Sparse Topology-Aware Pairwise Scoring for Large-Scale Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/deng26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/deng26n/deng26n.pdf) · [Code](https://github.com/DistriAI/SOPS)
  在指数稀疏骨架上学习时变通信边，将拓扑候选数限制到O(N log N)。

- **[2026-07][TACTIC] TACTIC: Task-Aware Sparse Coordination Graphs for Multi-Task Multi-agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/peng26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/peng26f/peng26f.pdf)
  以轨迹类别调节稀疏协调图，区分任务语义编码、边筛选和真正执行策略。

- **[2026-07][PL-MARL] Predictive Lightweight MARL for Resilient Coverage in Sparse-Signaling Aerial Networks** [arXiv] [Paper](https://arxiv.org/abs/2607.22109) · [PDF](https://arxiv.org/pdf/2607.22109)
  对长通信静默期预测邻居轨迹，以计算换广播频率，并单独核对覆盖质量与推理代价。

- **[2026-06][HetNet / MAH-PPO] Heterogeneous Policy Networks for Composite Robot Team Communication and Coordination** [arXiv] [Paper](https://arxiv.org/abs/2606.20962) · [PDF](https://arxiv.org/pdf/2606.20962)
  用异质图、类型策略与二值消息连接感知型和执行型机器人，分别测带宽、规模迁移和信道噪声。

## Contributing

欢迎补充相关论文、作者实现和基准资源。条目格式与来源要求见[CONTRIBUTING](CONTRIBUTING.md)。
