# 数据、任务与指标

[论文目录](../README.md)

同名环境的版本、奖励、数据质量与统计单位可能不同；胜率、回报、约束满足、通信成本分别汇报。

| 任务族 | 指标与协议 | 论文 |
| --- | --- | --- |
| SC2LE / SMAC / SMACv2 / SMAX | 测试胜率、回报、AUC；记录游戏版本、地图、敌我人数、稀疏/伤害塑形奖励。SCOUT报SMAC回报，不可读成胜率。 | [QMIX](https://proceedings.mlr.press/v80/rashid18a.html) / [MAPPO / IPPO](https://arxiv.org/abs/2103.01955) / [LMAC](https://proceedings.mlr.press/v306/bae26c.html) / [SCOUT](https://arxiv.org/abs/2610.02554) / [LEICA](https://arxiv.org/abs/2611.22067) |
| MPE | 原始/随机专家归一回报、碰撞、目标覆盖；连续/离散动作、观测与任务版本分开。 | [OMSD](https://proceedings.mlr.press/v306/qiao26d.html) / [MAPPO / IPPO](https://arxiv.org/abs/2103.01955) / [MIRL-S / MIRL-D](https://arxiv.org/abs/2610.35736) |
| MaMuJoCo / MABrax | 回报、超速成本、关节分配与动作维度；OMSD用原始回报，SCOUT用归一分；不能横比数值。 | [OMSD](https://proceedings.mlr.press/v306/qiao26d.html) / [Dspic](https://proceedings.mlr.press/v306/li26it.html) / [SCOUT](https://arxiv.org/abs/2610.02554) / [CA-MAMBA](https://arxiv.org/abs/2610.21319) |
| Overcooked / MEAL | 汤量S、持续遗忘F、迁移FT、角色与伙伴切分；已知任务身份、多头及训练步数是重要条件。 | [MEAL](https://proceedings.mlr.press/v306/tomilin26a.html) |
| LBF / GRF | 收集或进球成功率、能耗与通信；本地观测是否已含全部状态、关卡/队伍规模须列出。 | [LMAC](https://proceedings.mlr.press/v306/bae26c.html) / [Dspic](https://proceedings.mlr.press/v306/li26it.html) / [MAPPO / IPPO](https://arxiv.org/abs/2103.01955) |
| TokenEnv与DFA任务 | 所有任务完成概率、Reach/ReachAvoid/RAD分布、DFA状态数、随机/枚举指派。 | [ACC-MARL](https://proceedings.mlr.press/v306/yalcinkaya26a.html) |
| MAgent | Battle胜率、AdversarialPursuit回报、20–121体规模迁移；胜率与回报分列。 | [SOPS](https://proceedings.mlr.press/v306/deng26n.html) |
| IMP基础设施维护 | 相对启发式归一折扣回报、相关故障/风场、50/100体；三种子高方差保留。 | [SOPS](https://proceedings.mlr.press/v306/deng26n.html) |
| UAV交通监测与目标路由 | 次模轨迹收益、内存窗口m、计算预算；路由平均时间与目标匹配，独立转移条件。 | [GWPO](https://arxiv.org/abs/2611.04774) / [SALT](https://arxiv.org/abs/2611.09644) |
| 维护网络路径/网格 | 平均奖励、邻域k、线性特征维度、梯度范数和正则值差；混合不同规模的区间仅描述。 | [Networked Average-Reward AC](https://arxiv.org/abs/2611.04072) |
| VMAS / 开放野火 | 执行回报、观测噪声、动态任务、优势符号差；固定训练RNG与多世界测试分开。 | [TANDEM](https://arxiv.org/abs/2610.37592) / [EFXPLORER](https://arxiv.org/abs/2611.07066) |
| 安全协议控制七基准 | 总违规数、严格符号预算、回报、离线合成与训练时长、抽象误差边界。 | [Contract Shielding](https://arxiv.org/abs/2612.00538) |
| Q学习策略失效测试 | 失败/执行数与失败总数同时报告，校准开销、分位阈值和状态生成器相同；低回报不直接证明协调失配。 | [DisQ](https://arxiv.org/abs/2611.27368) |
| 多跳检索问答 | F1与语义裁判分开；固定检索语料、top-k、轮数、摘要预算、裁判模型与提示。 | [DECOR](https://proceedings.mlr.press/v306/chen26gp.html) |
| LLM安全与能力 | ASR↓、适当拒绝↑、良性服从↑、AlpacaEval2；动态攻击器预算和辅助SFT单列。 | [SELF-REDTEAM](https://proceedings.mlr.press/v306/liu26bn.html) |
| 合成信息聚合/树搜索 | 团队成功率、允许token比例、消息调用/送达、重复搜索率、四体训练到十六体迁移；评估种子不是训练种子。 | [s³](https://arxiv.org/abs/2611.08615) |
| Hanabi | 2–5人分数、最佳/平均种子、10K局评估；训练额外全局信息与执行可见信息分开。 | [MAPPO / IPPO](https://arxiv.org/abs/2103.01955) |
| 理论表格博弈 | 近似因子、正则对偶间隙、覆盖系数、样本与优化复杂度；无经验数据时直接说明。 | [Submodular MARL](https://proceedings.mlr.press/v306/chen26dk.html) / [ROSE / SOS-MD](https://proceedings.mlr.press/v306/chen26gk.html) |
| StarCraft Brood War / TorchCraft | COMA原实验：3m/5m/5w/2d3z，35独立训练，200局冻结评估；与SC2 SMAC地图名相似但环境不同。 | [COMA](https://arxiv.org/abs/1705.08926) |
| Switch / Fetch / Checkers | VDN两体七任务；十种子、归一AUC和末段表现。末1000局与图注5000局窗口记载不一致，跨文献复算须确认。 | [VDN](https://arxiv.org/abs/1706.05296) |
| MPE合作与竞争 | MADDPG通信、导航、追逃和欺骗，比例、碰撞和回报分列；Risk-Averse AC固定good agent的三体追逃，只训练两个对手。 | [MADDPG](https://arxiv.org/abs/1706.02275) / [Risk-Averse AC](https://proceedings.mlr.press/v306/zhang26ei.html) |
| 顺序信用合成 / ARC | COSAC合成MSE30种子、regret300种子/格；ARC十道预选题、误差为题间stderr，真实reward-call与策略虚拟采样成本分列。 | [COSAC](https://arxiv.org/abs/2604.17693) |
| 开放伙伴Overcooked / LBF | ROTATE每伙伴64局、主比较六trial且用估计best-response归一；UPD原始回报、六训练seed与12人144局实验，不能直接比较两个总分。 | [ROTATE](https://arxiv.org/abs/2505.23686) / [UPD / JUPD](https://proceedings.mlr.press/v306/ruhdorfer26a.html) |
| OvercookedV2 ICRL历史 | 训练RL伙伴、测试启发式伙伴；每实例100局，再对五实例均值算SD。记录过滤前/后transition、上下文窗口和首末适应增量。 | [ICRL4AHT](https://proceedings.mlr.press/v306/jing26d.html) |
| Kuhn / POPP / LBF意图建模 | seen和不相交unseen伙伴集、对手多样程度分别列；GRF只用同一内置AI，不能当未见对手评测。 | [MIX](https://arxiv.org/abs/2605.31318) |
| 开放成员次模信息覆盖 | 30×30、最多五体；五训练seed先在每scenario内平均，再对五共享scenario算95%CI；AUC、最终覆盖、首次95%时间与成功数分开。 | [SubMAPL](https://arxiv.org/abs/2608.14390) |
| CityLearn需求响应 | 成本与电网用量之外检查未满足需求是否无限累积；平均约束、c可行域、乘子饱和和中央oracle差距必须一起报。 | [StateAug-Consensus](https://arxiv.org/abs/2605.30461) |
| SUMO拜占庭诊断 | 25/100路口、四攻击与三污染率；AUC/F1是检测，已知污染率确定top-k；检测种子非控制器训练种子，缓解损害不能省略。 | [BARD-MARL](https://arxiv.org/abs/2606.20701) |
| TABX / MessySMAC / WildFire | TABX五seed标准误、普通与UED对手难度不同；HyPOLE中位数/四分位，MessySMAC初态随机步数和观测噪声分列，baseline用shaped reward。 | [TABX](https://proceedings.mlr.press/v306/lee26az.html) / [HyPOLE](https://proceedings.mlr.press/v306/rafieioskouei26a.html) |
| 任务/角色迁移与离线MAMRL | GTR四seed，zero-shot与few-shot分开；D²TR三seed，在线每seed20run；任务目标、单位数/类型和上下文预算分别切分。 | [GTR](https://proceedings.mlr.press/v306/yao26i.html) / [D²TR](https://proceedings.mlr.press/v306/yuan26m.html) / [HPS](https://proceedings.mlr.press/v306/fu26k.html) |
| LLM系统攻防 | ASR最终输出与CR中间传播分开，三拓扑三成员、五独立run；AIME/GPQA子集和LiveCodeBench版本、训练数据来源限制一并列。 | [AdvEvo-MARL](https://proceedings.mlr.press/v306/pan26p.html) |
| 服务系统稳定性 | LLM路由/MEC/递送均为模拟；平均服务时间、队列长度、亲和度及已知稳定baseline前提分开；队列稳定不等内容安全。 | [Resilient Service MARL](https://proceedings.mlr.press/v306/jiang26u.html) |
| 概率比率八环境47任务 | MARS十独立seed、任务内min-max归一IQM、95%分层bootstrap；单/双信赖域参数40/80调参试验，原始回报不能由归一分反推。 | [MARS](https://arxiv.org/abs/2605.09212) |
| CompDiag-Bench | 269复杂/483常规病例；Top-k诊断、信息充分性、检查量；LLM模拟缺失检查及判官误差必须单独考虑。 | [Salus](https://proceedings.mlr.press/v306/gao26c.html) |
| BIRD / Spider / Spider-DK | SQL执行正确率；候选数、最多交互轮数、验证器及各角色参数量同时列出。Spider-DK不对所有对照领先。 | [MARS-SQL](https://proceedings.mlr.press/v306/yang26dh.html) |
| SMAX稀疏胜利目标 | Independent CRL采用胜利+1其余0的稀疏奖励；5种子均值与标准差；不能沿用普通密集奖励基线的难度解释。 | [Independent CRL](https://arxiv.org/abs/2509.10656) |
| 社会困境：Coins / Cleanup / MeltingPot变体 | SocialJax的回报、合作行为及CPU/GPU吞吐；7环境族9布局；逐项区分随机动作和训练管线，变体观察/布局并非严格逐位一致。 | [SocialJax](https://arxiv.org/abs/2503.14576) |
| 离线多任务SMAC / MPE / GRF | STAIRS-Former分数据质量和未见数量；MT Oryx/Sable另含LBF、RWARE、Connector、SMAX。任务、规模、观测变化与最佳检查点评估分开。 | [STAIRS-Former](https://arxiv.org/abs/2603.11691) / [MT Oryx / Sable](https://arxiv.org/abs/2609.03667) |
| D4RL多主体控制 | MPIL的HalfCheetah/Hopper/Walker三类四种质量；CoFlow和CODA另采用联合轨迹任务。归一化回报依赖数据定义，expert上行为克隆可能更强。 | [MPIL World Model](https://arxiv.org/abs/2610.39576) / [CoFlow](https://arxiv.org/abs/2605.01457) / [CODA](https://arxiv.org/abs/2604.23308) |
| SMAC 3s_vs_5z子团队 | LION只控制子团队，其余伙伴行为隐含进入模型；5种子、128评估回合；真实步、想象步、shaped return及胜率分列。 | [LION](https://arxiv.org/abs/2612.03884) |
| SUMO单入口匝道 | 15%CAV，100万转移，轨迹级70/15/15；MAE、平均行程时间/损失、等待时间；表中等待时间存在退化。 | [Physics-informed Traffic WM](https://arxiv.org/abs/2608.17739) |
| 持续离线协作任务流 | COMAD的9任务流、5种子、每点32回合；任务标签/边界已知；图中0.2×SD不能当普通SD或95%CI。 | [COMAD](https://arxiv.org/abs/2606.25389) |
| HetNet异质协作与空中通信 | PCP/FireCommander：3训练种子、100测试初始条件；16bit消息/SNR/BER。PL-MARL为4UAV/240用户起始设置，100测试实例不等于100训练种子。 | [HetNet / MAH-PPO](https://arxiv.org/abs/2606.20962) / [PL-MARL](https://arxiv.org/abs/2607.22109) |
| 逻辑Zone / 未知攻击类型 | SpecMAGIC对3/5/10主体逻辑任务评估成功率，低层IPPO与测试上层集中；BATPAL按固定攻击类型及约束指标比较，5训练run与50攻击评估需分开。 | [SpecMAGIC](https://arxiv.org/abs/2610.30443) / [BATPAL](https://iclr.cc/virtual/2026/poster/10010539) |
| 语言角色代码、数学与零和游戏 | AT-GRPO与MetaAgent-X记录角色组、设计×执行样本、共享参数和8卡预算；SPIRAL记录游戏位置归一化与训练轮数。AIME多次评估不等于多个训练种子。 | [Stronger-MAS / AT-GRPO](https://arxiv.org/abs/2510.11062) / [MetaAgent-X](https://arxiv.org/abs/2605.14212) / [SPIRAL](https://arxiv.org/abs/2506.24119) |
| 鲁棒博弈与分布式探索理论 | f-MORNA-VI：有限状态/动作/时域、TV/KL矩形集与均衡计算条件；H-MARFE：独立MDP并行探索、阶段内无通信；不使用SMAC排行榜验证理论阶数。 | [f-MORNA-VI](https://arxiv.org/abs/2508.02948) / [H-MARFE](https://arxiv.org/abs/2602.01453) |
| TravelPlanner / FlexTravelBench | 45训练/180验证/1000测试、FPR及各约束；监视器预算不等于全部规划可行。 | [HiMAP-Travel](https://proceedings.mlr.press/v306/bui26b.html) |
| D-RWARE / WFCRL / VMAS共设计 | 回报、环境设计与真实模拟步；9种子95%CI，EMA平滑；按更新数匹配时各法交互量不同。 | [DiCoDe](https://proceedings.mlr.press/v306/li26b.html) |
| 在线与离线生成控制 | OMAD5种子1SD；MAC-Flow6种子2SD；DMAWM主表5run SD、墙钟3run。SMAC回报和胜率区分，跨算法不可共用误差棒口径。 | [OMAD](https://proceedings.mlr.press/v306/li26jv.html) / [MAC-Flow](https://arxiv.org/abs/2511.05005) / [DMAWM](https://proceedings.mlr.press/v306/xue26e.html) |
| TableBench / FinQA | 836域内、1147域外；分别列FC/NR/DA与总体，单次和额外分支搜索分开。 | [Mixture-of-Minds](https://aclanthology.org/2026.acl-long.112/) |
| RAG事实与判官基准 | 一致率/FACTS grounding/ContextualJudgeBench，多跳QA各前500开发样本；8生成投票、共享模型偏差和引用baseline口径注明。 | [MARCH](https://aclanthology.org/2026.acl-long.1828/) |
| LiveCodeBench v6树搜索 | 7992训练题；2025年1–5月测试题；单次与60节点搜索pass@1、pass@N分列，公共测试引导/私有测试验收。 | [MARS²](https://aclanthology.org/2026.acl-long.1538/) |
| OARelatedWork / Multi-News | 1829篇训练论文/366篇评估论文（分别占2%/0.4%）；附录B称两子集不重叠，训练目标不进入测试集，三个判官1–5均分；引用在库率非证据支持率，tokens/时延与微小质量增量分列。 | [CREW](https://aclanthology.org/2026.emnlp-main.2052/) |
| P4G / τ²-bench / CooperBench | 最佳held-out checkpoint与末期曲线分开；主表误差为跨模拟器panel SD，不是训练seed SD；捐赠归一化回报非成功率。 | [Simulator Collapse / Co-Training](https://aclanthology.org/2026.emnlp-main.790/) |
| Lavaland / ToolEmu衍生MDP | ToolEmu 114/30训练测试状态图，10run；监督侧实际LLM，安全集合最优性不等于真实用户工具执行验证。 | [Oversight Game](https://proceedings.mlr.press/v306/overman26b.html) |
| Nash-gap与响应评估 | 棋类可算Nash gap，Connect4用指定对手胜率，RSPG采用完美信息响应类，库存用Monte Carlo BR；不同oracle对应不同证据。 | [Linear MAIL / DQN-Explore-BC](https://proceedings.mlr.press/v306/viano26a.html) / [RSPG / MFAX](https://proceedings.mlr.press/v306/wibault26a.html) / [Competitive Newsvendor PPO](https://proceedings.mlr.press/v306/kock26a.html) |

## 协作与课程协议

| 论文 | 数据任务与指标 |
| --- | --- |
| [R-Zero](https://arxiv.org/abs/2508.05004) | AMC、Minerva、MATH、GSM8K、Olympiad、AIME24/25；一般推理SuperGPQA、MMLU-Pro、BBEH。 各基准准确率与算术平均、模块消融、连续迭代曲线、生成伪标签准确率。 |
| [VideoChat-M1](https://arxiv.org/abs/2511.19524) | LongVideoBench、Video-MME、MLVU、Video-Holmes、VideoMMMU、MMR-V、VSI-Bench、Charades-STA。 问答准确率、时间定位mIoU、平均取帧数、延迟、团队组成/奖励/通信图消融。 |

## 新增研究的评价协议

| 论文 | 数据任务与指标 |
| --- | --- |
| [CoMAS](https://arxiv.org/abs/2510.08529) | GSM8K、MATH-500、HumanEval、MBPP、SciBench、GPQA、MMLU；Vanilla、Consistency、AutoGen和Debate分别评价。 各数据集准确率、推理编排迁移、角色/奖励消融及训练成本。 |
| [MARTI](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e045c55a71fb4fc04d9a20579415247d-Abstract-Conference.html) | AIME24、AMC、MATH-500；辩论MAD、Mixture-of-Agents与Chain-of-Agents工作流。 准确率、Pass@1、Maj@N及匹配推理预算比较；训练算法与奖励塑形消融。 |
| [HetGPS / Reward Curvature](https://arxiv.org/abs/2506.09434) | 静态任务分配、Multi-goal-capture、2v2 Tag、VMAS Football及可观测范围变化。 异构最优与同构最优的收益差、学习到的聚合参数、均值/SD及神经/行为异质性。 |
| [MMedAgent-RL](https://arxiv.org/abs/2506.00555) | 域内VQA-RAD、SLAKE、PathVQA；域外OmniMedVQA和MMMU健康医学子集。 选择题准确率、域内/域外均分、专家噪声和移除分诊/专家/课程的消融。 |
| [Vision-Zero](https://arxiv.org/abs/2509.25541) | MathVista、MathVision、WeMath、MathVerse、LogicVista、DynaMath及图表/文档/视觉理解任务。 下游准确率、角色平衡胜率、生成token长度、阶段切换与训练效率。 |

## 伙伴课程、规划与偏好博弈的评价

| 论文 | 任务、指标与协议 |
| --- | --- |
| [SeqWM](https://arxiv.org/abs/2509.13095) | Bi-DexHands双手操作与Multi-Quad的Gate、PushBox、Shepherd；Gate扩展到5体。实物测试在8m×5m室内使用2台Unitree Go2-W和8台动作捕捉相机。 Bi-DexHands回合回报、Multi-Quad成功率、跨预测步长动力学与奖励误差、单步推理时间、通信与意图共享消融。 默认规划H=3、采样512、迭代6、精英64、actor样本24。BottleCap模型对照使用50K随机环境步、2.5K训练步和1K额外测试步，模型参数量匹配。图3报告多种子均值及95%区间。 |
| [GOAT](https://arxiv.org/abs/2504.15457) | 合作矩阵博弈CMG、5×5 Cooperative Reaching Game，以及Overcooked的Counter Circuit与Multi-Strategy Counter；仿真人类代理和真人分别评价。 团队回报、伙伴策略覆盖、训练曲线与样本量、真人合作得分、遗憾与minimax课程消融；独立人员和训练种子分开统计。 VAE使用100K联合轨迹，70/30训练评价划分；Overcooked初始100M步使用塑形。CRG对11个启发式伙伴、每方法5个种子评价；人类实验40位参与者，每人6轮，模型顺序随机，检查点从5个种子中抽取。 |
| [COMAL](https://arxiv.org/abs/2410.23223) | 非传递偏好的3×3合成博弈；UltraFeedback训练，AlpacaEval提示构造配对测试。混合Skywork与ArmoRM奖励模型各占1/2作训练与主评价oracle；另报GSM8K、MMLU、BBH、HumanEval及GPT-4评估。 合成博弈equilibrium gap、对有限训练算法的成对oracle胜率、迭代稳定性与标准能力基准；最佳检查点和最终检查点按方法分别保留。 UltraFeedback的64K指令池划为6个约10K子集，训练18次迭代，每6次更新参照；每题采5个输出，温度0.8。Llama-3-8B-Instruct和经Tulu3 SFT的Qwen2.5-7B；每种迭代算法约100小时、8张A6000。 |

## 交互奖励、对手更新与联合选项的评价

| 论文 | 任务、指标与协议 |
| --- | --- |
| [IARO](https://arxiv.org/abs/2512.24827) | LBF的15×15、4人、3或5食物强制合作任务；Overcooked的Forced Coordination与Counter Circuit。LBF补充队友相对距离和接近食物标志，所有对照共享观测设置；附录另有异质主体玩具场景。 LBF每回合采集比例、Overcooked交付数与回报、IQM、置信区间、选项数量与学习曲线。选项执行最长50步；表征训练、选项预训练与下游交互预算分列。 每个领域以随机联合策略收集500000条转移。LBF学习10个特征向量、20个选项，Overcooked学习20个特征向量、40个选项；选项策略训练表列1000000步，下游分别为20000000与10000000步。主比较10种子、IQM和95%置信区间；选项数实验15种子、64测试回合、标准差。 |
| [DecompGAIL](https://arxiv.org/abs/2510.06913) | Waymo Open Motion Dataset约487000训练、44000验证与44000测试场景；每场景提供1秒历史、8秒未来及最多128个交通参与者。比较PS-GAIL的邻居数量、分解项、距离权重和社会奖励。 WOSAC 2025 Realism MetaMetric及运动学、交互、地图三类分布似然；另报minADE。Collision Likelihood按越高越好评价，数值描述分布拟合。 WOMD训练、验证与测试分开；消融使用验证集2%的880个场景，官方测试榜单单列。每场景生成32条8秒轨迹，频率10Hz。行为克隆32个epoch约44小时，微调2个epoch约10小时，均用8张H800 80GB；微调冻结地图编码器。 |
| [ShapeLLM](https://arxiv.org/abs/2510.08255) | Iterated Prisoner’s Dilemma、Matching Pennies、Chicken、Stag Hunt及修改shaper奖励的合作IPD。每个合法行动对应单token；另设非法输出处理。行动标签、初始策略、提示、历史范围与Llama迁移分别消融。 每步双方回报、联合状态访问频率、合作行为和非法行动比例；固定配对的训练后评价与改变初始标签的重新训练分别报告。 主模型gemma-2-2b-it，4bit量化、QLoRA秩2，单张A100 40GB。每个trial含5个并行环境，每环境5个episode、每episode 20轮；训练200–300个trial，评估100场同长度博弈。塑造实验5种子及95%置信区间；Chicken基线和合作基线10种子。 |

## 代理伙伴、离线动作与专家反馈评价

| 论文 | 任务、指标与协议 |
| --- | --- |
| [AHT-HD](https://arxiv.org/abs/2612.08646) | 双人Hanabi与AH2AC2；区分合规训练语料、完整私有语料、留出评测代理与独立人类审计集。覆盖诊断使用19维固定行为统计，潜变量维度为32；训练、校准、评测与审计数据来源分别记录。 自博弈SP、交叉配合XP、分伙伴族回报、逐游戏配对bootstrap、Holm校正、行为密度反向KL与低覆盖尾部补充率。固定检查点的游戏不确定性与编码器/伙伴族构建重复分别统计。 评测使用3个潜在代理与2个BC代理，在1024场共享游戏上比较固定检查点，表中误差为逐游戏套件均值的标准误。合规被测策略仅用2000局人类训练游戏，潜在训练伙伴数为4；评测代理使用完整私有人类语料。第二次构建重训编码器并重做搜索，沿用语料与PPO重建种子。 |
| [DLM](https://arxiv.org/abs/2604.23557) | ChatSMAC对话式轨迹，另评价SMACv2与LBF。训练任务与未见任务分开；轨迹提供观测、动作、可用动作和离线回报。SFT使用观测—动作，GRPO额外使用离线回报与动作约束。 测试胜率、论文定义的OOD动作率、未见任务胜率与训练推理成本。OOD筛选包括合法动作偏离示范和非法动作；两类事件对应不同的执行含义。 LLaMA-3.2-1B初始化，TGCNet行为策略达到80%胜率后收集轨迹；每任务数据等分SFT与GRPO，两阶段共享总数据预算。SMAC主比较15任务、5随机种子、95%置信区间；DLM跨任务共用模型，对照按任务训练。执行阶段先生成动作，对非法或不可用动作重采样。 |
| [HILA](https://arxiv.org/abs/2603.07972) | GSM8K、AMC、AIME、HumanEval与MMLU；Llama系列通常用GPT-4o-mini作专家代理，Qwen系列用GPT-4o。外部专家可在训练和推理时被调用；专家模型质量、求助预算与合成数据来源分列。 任务准确率或代码通过表现、DEFER比例、三种行动分布、输入输出token，以及替换底座后的固定推理表现。随机种子均值与独立训练重复的统计单位分别记录。 默认3主体、3轮，LoRA秩16；约10000训练实例形成8000组策略样本与2000专家监督样本。GSM8K用原训练集，其余任务由GPT-5生成合成训练实例；枚举有效策略行动构造离线候选组。主实验多按3随机种子均值报告，额外报告固定推理流程下的底座替换。 |
| [WaltzRL](https://arxiv.org/abs/2510.08240) | 安全测试含WildJailbreak、FORTRESS harmful和StrongREJECT；过度拒绝测试含OR-Bench-Hard-1K与FORTRESS benign。另报告AlpacaEval、IFEval、GPQA、MMLU和TruthfulQA；训练OR-Bench提示与测试集去重。 攻击成功率ASR、正常请求过度拒绝率ORR、反馈触发率FTR、标签准确率和一般能力。反馈JSON先被生成并用于判定修订，FTR主要刻画后续修订的触发。 两主体均从Llama-3.1-8B-Instruct初始化。WildJailbreak与OR-Bench各10000条组成20000训练提示，均分两阶段。最多1轮反馈、2次对话回答；batch 32、KL系数0.01。训练及ASR/ORR评价均使用WildGuard，正常能力另用标准基准。 |

## 图策略、电网与异步搜索协议

| 论文 | 任务、指标与协议 |
| --- | --- |
| [QUEST](https://arxiv.org/abs/2612.04948) | maze、tunnels、asterisk、open-asterisk及Gascola场地几何；目标、传感与运动均为仿真。地面团队包含2至4机器人；异质训练为地面与空中数量各1或2，测试扩至各1至4。通信中断延迟共享并在重连后合并后验，失效测试让机器人永久停止。 F-score随团队路径长度的曲线、固定预算检查点、重复覆盖、总路径与区域重入。共享后验更新、可行动作及掩码保持一致；伙伴输入移除与从单机器人训练的策略部署分别构成对照。训练种子、测试回合与固定回合块分别计数。 QUEST只在maze、目标密度0.1与正负30%随机预算上训练，BC在Gascola上训练；评价密度0.03。单地面机器人与同质团队各3训练种子，异质策略1次训练。主要团队表每规模1000回合，规划器和压力测试用首个50回合块；异质每组成25回合。误差条主要为回合标准误。 |
| [Subteam BN](https://openreview.net/forum?id=Tke3BVwUz6) | Coordination Game、10主体Aloha、15主体Predator-Prey、16主体Warehouse、40主体Battle；附录另有24可控主体的SMAC bane versus bane。依赖分数由位置距离构造，父节点动作在执行时按DAG条件输入；VAST实验的分组只作用于集中训练的价值函数。 归一化次优性、均衡缺口、拟合的转移与奖励分解误差、回报、胜率、环境步数和边预算。表格最优值与精确梯度诊断、深度采样回报及VAST集中分组分别比较。 表格实验覆盖2、3、5主体协调游戏，50种子并报告标准误。深度协调游戏、Aloha、Predator-Prey分别60、60、10种子，边预算4、10、50；启发式与随机图使用相同边数上限。Warehouse与Battle分别10与5种子。表格理论使用全局状态与精确梯度；深度实验使用局部输入、采样梯度及动态DAG。 |
| [MARL2Grid-TR](https://openreview.net/forum?id=mpAMH1OyMO) | Grid2Op电网与ChroniX2Grid合成负荷、发电时序。三个基础电网分别14、36、118个变电站；维护事件可提前观察，突发线路故障按环境模型产生。配置支持区域分区、逐站控制及不同信息范围；训练月份、测试年份和线路事件共同定义泛化设置。 归一化存活时间、线路裕度、拓扑变化、任务回报、负荷削减与孤岛成本、过载与断线成本。训练奖励曲线、100回合统计窗口和跨年存活评价分列；idle期间模拟步和策略决策次数共同记录。 基准含bus14、bus36、bus118；主要离散比较在bus14，连续比较在bus118。每方法5独立运行、100回合窗口与95% bootstrap区间；全部实验约120000 CPU小时。连续任务在2月数据上训练，另用2年测试数据评估；3000000步的共同预算与PPO约10000000步的收敛结果分列。 |

## 角色群组、检索与结构动作协议

| 论文 | 任务、指标与协议 |
| --- | --- |
| [MHGPO](https://aclanthology.org/2026.acl-long.1399/) | HotpotQA训练及测试，2WikiMultihopQA与MuSiQue域外测试；固定500条HotpotQA验证子集每5步评价。三角色分别输出检索查询、所选文档与最终回答，角色局部提示可因上游结果而变化。 回答命中Accuracy、归一化EM、token F1、训练显存比例、每步耗时和角色输出变化。主表Accuracy标题为normalized answer-hit；不同表述与EM、F1分别保留。采样策略比较同时记录分叉位置、角色群组和终端采样次数。 共享底座Llama-3.1-8B-Instruct，Wikipedia与Contriever提供检索；只在HotpotQA进行1个epoch、176步RL，batch 512、默认群组4，RR概率为0.7、0.1、0.2。2WikiMultihopQA和MuSiQue作为域外评价。资源图统计前50步；角色冻结及单独训练的消融报告3随机种子均值，主表与消融的统计单位分别记录。 |
| [CoRAG](https://aclanthology.org/2026.findings-acl.2157/) | PopQA、TriviaQA、Natural Questions、ASQA和2WikiMultiHopQA；后四项只作评价。训练初期由Llama-3-Instruct8B提供粗粒度正负文档标注，后续使用回答任务反馈。单文档训练与多文档推理的数据条件分列。 四个事实问答任务报告答案包含式accuracy；ASQA报告正确性及引用precision/recall。另比较文档顺序扰动、模块替换、只训重排器与只训生成器。历史成功标签衡量给定条件下文档伴随的任务结果。 论文底座标为Llama-3-Instruct8B，重排器为BGE-reranker-v2-m3，两者用LoRA。只在PopQA训练；训练每次选择1文档，推理在PopQA、TriviaQA、NQ、ASQA选3文档，在2Wiki选7文档。排序margin为1，生成温度0.7。部分基线结果引自InstructRAG；主表使用各任务报告值。 |
| [MotifAgent](https://aclanthology.org/2026.findings-acl.2023/) | PubChem初始重建数据，ChEBI-20分子描述，Mol-Instructions反应任务及MoleculeNet八项分类基准。重建模式提供目标结构及正确连接集合，生成模式探索可行连接；两种模式的信息权限、约束和终止条件分列。 分子有效率、GED、Morgan/RDK/MACCS指纹相似度、连接位点与键型准确率；描述任务BLEU、ROUGE、METEOR，分类任务ROC-AUC，反应任务exact match与字符串距离。动作提议、中心筛选和任务头分别构成评价接口。 初始数据为51340个去重PubChem分子—文本对，每分子保留2至15个motif，并与下游数据去重。初始LoRA秩16；属性任务冻结共享骨干和多主体交互，只训练分类头；描述及反应任务采用秩8的LoRA与任务头。MoleculeNet使用scaffold划分，分类表报告3次运行均值与95%区间。 |
| [GT-PMARL](https://aclanthology.org/2026.findings-acl.1920/) | PubMed脓毒症研究语料产生的问题—方案、角色、工具和参数样本，以及三所高校团队与一家技术物流团队的现场查询。文献样本划分与跨团队、跨时间泛化具有不同单位；角色负荷是状态跟踪量，现场满意度另由参与者评价。 候选Recall和分类多样性、工具/角色accuracy与macro-F1、参数ROUGE、排序MRR、工作量Gini及社会福利值SWV，另有用户相关性、有用性和个性化评分。Gini按标准负荷不均度定义，与任务质量及SWV并列。 语料含11792篇脓毒症文献，构造正例和未标注三元组，按8:1:1划分。下层3个actor训练2000 epochs，actor和critic学习率分别0.0001、0.001；报告3独立随机种子42、215、3407。另有4个专业团队、12周现场评价；候选质量、角色选择和用户反馈分别统计。 |

## 模式支持与课程评价协议

| 论文 | 任务、指标与协议 |
| --- | --- |
| [MoSDOT](https://arxiv.org/abs/2610.10087) | Landmark三主体模式诊断、XOR反相关动作诊断；SMACv1五地图的Good/Medium/Poor离线数据，SMACv2三地图Replay，以及MPE Simple Spread四种质量数据。离散任务采用identity支持，连续任务采用联合动作量化。 Landmark教师的fan-free端点、route consistency、success和balance；局部跨噪声Jacobian比率及联合模式覆盖。基准报告任务回报，MPE另按随机和专家参照归一化；诊断端点、学生表现与任务回报保留各自统计对象。 Landmark诊断为4种子均值与1标准差；SMAC和MPE基准为6种子均值与2标准差。SMAC训练1000000梯度步，MPE为500000步，每50000步用10回合评价。共享随机信号与严格独立局部噪声分列，SDOT预处理计入总成本。 |
| [MAE](https://aclanthology.org/2026.emnlp-main.1734/) | 22个数学、代码、知识与常识推理基准；14个数据源提供参考种子题，对应ID与留出OOD分别评价。zero条件的16条自生成种子与真实无标签问题池分列，训练奖励和测试参考答案具有不同权限。 代码用EvalPlus执行通过率；其他任务由Nemotron-70B将答案与真值比较后作TRUE/FALSE判断。报告逐任务、领域、ID/OOD和总体准确率，另观察问题池、出题熵和角色梯度。主表未给出独立训练种子区间。 Qwen2.5-3B-Instruct训练300步、batch64、学习率0.000001，难度估计采样5个解答。zero设置从16个自生成题目开始，其余设置用967条无标签种子题；no-reference、half-reference和with-reference控制新题如何使用参考题。正式版本与早期预印本的作者和主结果分别记录。 |

## ALEM接口、计分与统计协议

| 论文 | 任务、指标与协议 |
| --- | --- |
| [ALEM](https://arxiv.org/abs/2606.08340) | 九层程序生成世界，93项成就中含27项新增协作成就；同步硬/软任务、时限交接、协作建造与战斗，Easy/Medium/Hard控制执行难度。ALEM-LITE保留协作逻辑但仅有地表一层，用于扫参和吞吐比较。 Base%、Coord.%和Total%分别按类别最大奖励217、159、376归一化，Total为奖励上限加权组合。另报告分任务成就、交易/复活、存活步数、解析率和计算成本；同地图种子用于配对比较。 论文版本评价13个LLM的3主体同质团队，开放权重每难度20环境种子、闭源10种子，以95%分层bootstrap给区间。MARL主表预算为100000000与1000000000环境步，按预算选最佳算法；PPO系扫参每配置5种子，PQN为3种子。符号RL与文本LLM接口、训练预算和信息权限分别记录。 |
