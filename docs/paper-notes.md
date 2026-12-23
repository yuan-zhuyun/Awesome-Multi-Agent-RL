# 论文详解

[返回论文目录](../README.md)

每篇分别列方法、实验协议、结果和适用边界。不同环境、样本预算、奖励与误差棒定义的数值不组成统一排行榜。

## [2017-05] COMA

Counterfactual Multi-Agent Policy Gradients

**作者：** Jakob Foerster；Gregory Farquhar；Triantafyllos Afouras；Nantas Nardelli；Shimon Whiteson

**论文：** [AAAI 2018](https://ojs.aaai.org/index.php/AAAI/article/view/11794) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/11794/11653)

**方法：** 中央critic输入状态及其他体动作，一次前向输出该体全部动作Q；减去自身策略加权Q基线。基线与已采样自身动作无关，期望梯度不被改变。

**实验协议：** 共享GRU actor；35次独立训练，每100训练episode冻结并测200局；图带为一标准差。训练可见全状态，部署仅局部历史。

**数据与任务：** StarCraft Brood War/TorchCraft：3m、5m、5w、2d3z；非SC2 SMAC

**指标：** 平均胜率、训练episode数、独立训练间SD

**结果与负例：** 四场景中优于IAC和central-QV；central-V亦落后。对中央已发表控制器的最好策略比较使用不同视野与宏动作条件，不作为同协议排名。

**适用边界：** 反事实优势是策略条件下的边际信用，不是Shapley值或因果贡献。收敛命题须兼容critic、双时间尺度等条件；离散动作实验不能直接证明连续动作扩展。

**日期：** 2017-05（首次预印本年月；正式出处另列）；首次预印本 2017-05-24

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2017-06] MADDPG

Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments

**作者：** Ryan Lowe；Yi Wu；Aviv Tamar；Jean Harb；Pieter Abbeel；Igor Mordatch

**论文：** [NeurIPS 2017](https://proceedings.neurips.cc/paper/2017/hash/68a9750337a418a86fe06c1991a1d64c-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2017/file/68a9750337a418a86fe06c1991a1d64c-Paper.pdf) · [Code](https://github.com/openai/maddpg)

**实现说明：** OpenAI已归档此实现。主仓库提供MPE训练与集中式critic，代码经重构，结果可能与原论文不同。策略集合与策略估计的原始实现由作者在README中另列。

**方法：** 每体独立中央Q接收联合动作/状态信息，局部确定性actor由对自身动作的Q梯度更新；回放、目标网络；可拟合其他体策略，另每episode抽取一个子策略形成ensemble。

**实验协议：** 二维粒子环境，合作与竞争奖励均有；主干2×64 MLP，离散通信用Gumbel-Softmax；训练后再平均1000评估迭代。

**数据与任务：** MPE：合作通信/导航、追逃、物理欺骗、keep-away、隐蔽通信

**指标：** 回报、到达率、碰撞次数、对手配对归一分；不同任务单位不同

**结果与负例：** 合作通信到达84%；两landmark物理欺骗约94%；追逃MADDPG追DDPG为16.1碰撞/局，反向10.3。ensemble在配对竞争任务更稳健。

**适用边界：** 联合动作条件化使给定状态/动作的环境转移独立于策略参数，不保证函数逼近和回放下全局收敛；critic输入随团队规模增长。1000评估迭代不等1000训练种子，经典场景不能代表任意开放团队。

**日期：** 2017-06（首次预印本年月；正式出处另列）；首次预印本 2017-06-07

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2017-06] VDN

Value-Decomposition Networks For Cooperative Multi-Agent Learning

**作者：** Peter Sunehag；Guy Lever；Audrunas Gruslys；Wojciech Marian Czarnecki；Vinicius Zambaldi；Max Jaderberg；Marc Lanctot；Nicolas Sonnerat；Joel Z. Leibo；Karl Tuyls；Thore Graepel

**论文：** [arXiv · 经典基础](https://arxiv.org/abs/1706.05296) · [PDF](https://arxiv.org/pdf/1706.05296)

**方法：** Q_joint≈ΣQ_i(local_history,action_i)，TD误差通过求和回传；LSTM、dueling、多步trace，可结合权重共享、身份编码及层间通信。局部效用不要求是某个单体奖励的真实Q。

**实验协议：** 两体，七个网格任务；十随机种子、50000训练episode；轨迹长度8、λ=.9；AUC和末段表现按每任务最佳结构归一。

**数据与任务：** Switch/Fetch三个地图各一，Checkers一图；3×5×5 RGB局部观测

**指标：** 归一学习曲线AUC、归一末段团队分、效用事件轨迹

**结果与负例：** 加性分解整体优于独立学习和组合动作中央控制；共享缓解单走廊Fetch lazy-agent，但Checkers不对称奖励下共享会受损；低层通信在这些任务更快。

**适用边界：** 加性结构是表示假设，不能表示任意交互Q；效用峰值可作解释但不等唯一或因果信用。正文末1000局与图注末5000局的窗口记载不一致，不把二者混成精确复算口径；仅两体不证明规模泛化。

**日期：** 2017-06（首次预印本年月；正式出处另列）；首次预印本 2017-06-16

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2018-07] QMIX

QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning

**作者：** Tabish Rashid；Mikayel Samvelyan；Christian Schroeder de Witt；Gregory Farquhar；Jakob Foerster；Shimon Whiteson

**论文：** [ICML 2018](https://proceedings.mlr.press/v80/rashid18a.html) · [PDF](https://proceedings.mlr.press/v80/rashid18a/rashid18a.pdf)

**方法：** DRQN局部效用，状态超网络产生非负混合权重，端到端TD目标；单调性保证学得总Q的argmax一致，不要求总Q为简单加和。

**实验协议：** ICML2018正式正文；六个SC2LE微操图，20运行95%CI，每100训练episode用20greedy评估；双步矩阵例5000episode全探索。

**数据与任务：** 双步合作矩阵博弈；SC2LE3m/5m/8m/2s3z/3s5z/1c3s5z

**指标：** 测试胜率、联合Q表、训练曲线与状态/非线性混合消融

**结果与负例：** 双步博弈QMIX选回报8而VDN选7；8m上VDN/启发式已较强，差距不普遍。

**适用边界：** 单调性是IGM充分非必要条件，不能精确表示任意联合Q或博弈互作；个体效用不等个体真实回报/因果贡献。原SC2LE版本与后续SMAC/SMACv2须区分。

**日期：** 2018-07（会议年月）；论文集上线 2018-07-03

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2021-03] MAPPO / IPPO

The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games

**作者：** Chao Yu；Akash Velu；Eugene Vinitsky；Jiaxuan Gao；Yu Wang；Alexandre Bayen；Yi Wu

**论文：** [NeurIPS 2022 · Datasets and Benchmarks](https://proceedings.neurips.cc/paper/2022/hash/9c1535a02f0ce079433344e14d910597-Abstract-Datasets_and_Benchmarks.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2022/file/9c1535a02f0ce079433344e14d910597-Paper-Datasets_and_Benchmarks.pdf)

**方法：** MAPPO中心状态critic仅训练使用、actor局部执行，IPPO两者局部；同质环境共享参数，价值归一和含局部/全局特征的critic配置。

**实验协议：** NeurIPS2022 Datasets and Benchmarks正式正文；MPE10种子、SMAC/GRF6、Hanabi至少3；SMAC报告每seed末十评估中位再跨seed中位。

**数据与任务：** MPE、SMAC、Google Research Football、Hanabi2–5人

**指标：** 回报/胜率、样本效率、归一/critic输入/epoch/minibatch/clipping消融

**结果与负例：** GRF Corner65.53对QMIX16.10；Hanabi五人平均23.04对IPPO20.75；困难SMAC增加epoch或分割更多minibatch反而降低表现。

**适用边界：** 强基线依赖相应输入和调参，不是PPO普遍支配；部分SOTA引原文且TiKick有预训练，不是等数据比较。Hanabi最佳种子与跨种子平均、SMAC中位与其他均值不可混合。

**日期：** 2021-03（首次预印本年月；正式发表2022年）；首次预印本 2021-03-02

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2024-10] COMAL

COMAL: A Convergent Meta-Algorithm for Aligning LLMs with General Preferences

**作者：** Yixin Liu; Argyris Oikonomou; Weiqiang Zheng; Yang Cai; Arman Cohan

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5447eef63ec8544bd3a06a9d36efec6b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2410.23223v2) · [Code](https://github.com/yale-nlp/COMAL)

**方法：** 将一般偏好建为对称零和博弈；内层求解相对当前参照的KL正则Nash策略，外层再移动参照。理论在存在与初始策略同支持的Nash解、精确内层或满足进展条件的近似内层下分析最后迭代；实际以INPO等偏好优化器实例化。

**实验协议：** UltraFeedback的64K指令池划为6个约10K子集，训练18次迭代，每6次更新参照；每题采5个输出，温度0.8。Llama-3-8B-Instruct和经Tulu3 SFT的Qwen2.5-7B；每种迭代算法约100小时、8张A6000。

**数据与任务：** 非传递偏好的3×3合成博弈；UltraFeedback训练，AlpacaEval提示构造配对测试。混合Skywork与ArmoRM奖励模型各占1/2作训练与主评价oracle；另报GSM8K、MMLU、BBH、HumanEval及GPT-4评估。

**指标：** 合成博弈equilibrium gap、对有限训练算法的成对oracle胜率、迭代稳定性与标准能力基准；最佳检查点和最终检查点按方法分别保留。

**结果与条件：** 表1、2中，对所列其他算法的最低胜率为Llama-3的60.25%和Qwen2.5的56.89%。表3 Llama-3的Arena-Hard为41.3，对Iter-IPO为43.8；通用能力与所训练偏好oracle的比较各有变化。

**适用范围：** 主胜率评价使用训练时同一混合偏好oracle，独立GPT-4评价另外报告。实验采用有限神经网络优化和有限对手；最后迭代理论保留支持与内层进展条件。Iter-IPO/INPO的小正则结果取最佳检查点，COMAL取18次迭代末检查点。

**日期：** 2024-10 (首次预印本年月；正式出处ICLR 2026)；首次预印本 2024-10-30

**正文版本：** arXiv 2410.23223v2

**论文位置：** PDF 3, 4, 5, 6, 8, 9, 10, 11

## [2025-04] GOAT

Improving Human-AI Coordination through Online Adversarial Training and Generative Models

**作者：** Paresh Chaudhary; Yancheng Liang; Daphne Chen; Simon S. Du; Natasha Jaques

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b837547467ea02deebdc9677d7f5a0be-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2504.15457v4) · [Code](https://github.com/pareshrchaudhary/goat_overcooked)

**方法：** 先用合作种群轨迹训练并冻结VAE；REINFORCE对抗器选择潜变量，以伙伴自博弈回报减伙伴—Cooperator交叉回报构造遗憾信号，Cooperator用PPO更新。潜变量KL惩罚约束搜索，课程随Cooperator的弱项在线变化。

**实验协议：** VAE使用100K联合轨迹，70/30训练评价划分；Overcooked初始100M步使用塑形。CRG对11个启发式伙伴、每方法5个种子评价；人类实验40位参与者，每人6轮，模型顺序随机，检查点从5个种子中抽取。

**数据与任务：** 合作矩阵博弈CMG、5×5 Cooperative Reaching Game，以及Overcooked的Counter Circuit与Multi-Strategy Counter；仿真人类代理和真人分别评价。

**指标：** 团队回报、伙伴策略覆盖、训练曲线与样本量、真人合作得分、遗憾与minimax课程消融；独立人员和训练种子分开统计。

**结果与条件：** 真人评价中，相对GAMMA的增益在Counter Circuit约3%，在Multi-Strategy Counter约38%；复杂布局与简单布局的收益幅度不同。附录报告Overcooked主要训练约24–36 GPU小时。

**适用范围：** 遗憾参照来自生成伙伴的自博弈回报，未单独求出该伙伴的最优响应值。冻结生成器的合作行为支持由预训练种群和VAE质量决定；每次课程信号需自博弈及交叉配合两组环境采样，生成器预训练与Cooperator训练成本分别保留。主文PPO与附录MAPPO实现口径按各自描述记录。

**日期：** 2025-04 (首次预印本年月；正式出处ICLR 2026)；首次预印本 2025-04-21

**正文版本：** arXiv 2504.15457v4

**论文位置：** PDF 4, 5, 6, 7, 8, 9, 15

## [2025-05] ROTATE

ROTATE: Regret-driven Open-ended Training for Ad Hoc Teamwork

**作者：** Caroline Wang；Arrasy Rahman；Benjamin Nativi；Johnny Liu；Jiaxun Cui；Yoonchang Sung；Peter Stone

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/150582) · [PDF](https://arxiv.org/pdf/2505.23686)

**方法：** 交替训练伙伴/其best response与ego，结合XP/SP状态的regret及competence权重；生成伙伴存population buffer，ego均匀采样旧伙伴。需要任意中间状态reset或从XP切换SP采样。

**实验协议：** 相同环境交互数；六任务、9–13个IPPO/BRDiv/规则测试伙伴，每伙伴64局；主比较六训练trial、其他三，95%bootstrap；BR归一上界由RL估计并可上修。

**数据与任务：** LBF、Overcooked CR/AA/CC/CoR/FC、sabotage矩阵游戏

**指标：** 按伙伴归一回报、训练回报、逐状态regret、sabotage概率

**结果与负例：** 六任务五项最高均值；AA由Minimax Return更好。中等competence权重的测试回报优于最合作训练伙伴；高训练回报不等开放团队泛化。

**适用边界：** 理论能力下界对优化后伙伴和指定状态混合成立，不是有限PPO训练保证；部分可观测扩展需共享recurrent belief。测试伙伴构造/归一best-response近似会影响比较，人类proxy不等真人部署。

**日期：** 2025-05（首次预印本年月）；首次预印本 2025-05-29

**论文位置：** PDF 7, 8, 9。

## [2025-05] MMedAgent-RL

MMedAgent-RL: Optimizing Multi-Agent Collaboration for Multimodal Medical Reasoning

**作者：** Peng Xia; Jinglu Wang; Yibo Peng; Kaide Zeng; Zihan Dong; Xian Wu; Xiangru Tang; Hongtu Zhu; Yun Li; Linjun Zhang; Shujie Liu; Yan Lu; Huaxiu Yao

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/83e25d16305255ae61e2cfb34639e177-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.00555v3)

**方法：** 分诊GP以模态对应科室标签做GRPO，固定专家提供建议，主治GP按专家全对/部分对/全错的课程训练；熵系数随专家可靠性调节。

**实验协议：** Qwen2.5-VL；7候选科室、3位专家；rollout和训练batch均128，每题8 rollouts，温度1.0、学习率1e−6。难度标签用于训练课程，测试分层为事后分析。

**数据与任务：** 域内VQA-RAD、SLAKE、PathVQA；域外OmniMedVQA和MMMU健康医学子集。

**指标：** 选择题准确率、域内/域外均分、专家噪声和移除分诊/专家/课程的消融。

**结果与负例：** 表1 7B域内/域外均分73.3/72.6，TTS后76.1/76.6；表2去C-MARL时MMMU为50.2，完整71.9。

**适用边界：** 训练的是分诊和主治策略，专家角色固定；专家调用和TTS采样增加资源。科室标签来自数据模态，实验测医学VQA与建议噪声处理，真实临床流程还需要独立验证。

**日期：** 2025-05 (首次预印本年月；正式出处ICLR 2026)；首次预印本 2025-05-31

**正文版本：** arXiv 2506.00555v3

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9

## [2025-06] FIM

Focusing Influence Mechanism for Multi-Agent Reinforcement Learning

**作者：** Yisak Park；Sunwoo Lee；Seungyul Han

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/155238) · [PDF](https://arxiv.org/pdf/2506.19417)

**方法：** AFI比较联合动作预测变化与逐体随机动作反事实，并以eligibility trace放大持续影响；SFI按归一状态差分经验熵的负softmax加权，EMA更新维度权重；QMIX加内在奖励。

**实验协议：** 五训练种子均值/SD；SMAC/SMACv2采用终局稀疏胜平负+1/0/−1，GRF胜+100/负−1；与密集奖励QMIX参考分开。

**数据与任务：** Push-2-Box、SMAC五图、SMACv2三图、GRF八个半场/全场场景

**指标：** 成功/胜率、状态变化熵、影响trace及组件消融

**结果与负例：** Push-2-Box仅完整FIM可靠解决，AFI或SFI单独不足；论文所测SMAC/GRF曲线整体领先。不能从图中文字提取精确终局百分比，保留定性结果。

**适用边界：** 差分边际熵是条件熵的代理，低变化不必然意味着任务关键；影响依赖学习动力学、状态表征和随机反事实分布。内在奖励与胜率提升不等贡献的因果识别，最佳超参数及密集/稀疏奖励预算须分开。

**日期：** 2025-06（首次预印本年月）；首次预印本 2025-06-24

**论文位置：** PDF 4, 5, 6, 7, 8。

## [2025-06] HetGPS / Reward Curvature

When Is Diversity Rewarded in Cooperative Multi-Agent Learning?

**作者：** Michael Amir; Matteo Bettini; Amanda Prorok

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7d00324144e3158b5824a69f7fa1a0bb-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.09434v4) · [Code](https://github.com/proroklab/HetEnvDesign)

**方法：** 比较同构与异构努力分配的最优团队收益；Schur曲率刻画静态分配模型的异质收益，HetGPS在可微模拟器中直接更新环境参数，同时用MARL训练两类团队。

**实验协议：** 矩阵博弈N=M=4训练12M步；目标覆盖与2v2 Tag在30M帧、9种子下比较；环境参数搜索90M帧、13种子。分别考察Softmax和Power-Sum聚合族。

**数据与任务：** 静态任务分配、Multi-goal-capture、2v2 Tag、VMAS Football及可观测范围变化。

**指标：** 异构最优与同构最优的收益差、学习到的聚合参数、均值/SD及神经/行为异质性。

**结果与负例：** 任务内Schur凹聚合对应零异质最优收益差；严格Schur凸内聚合与严格单调外聚合在非平凡条件下可获正收益差。具身实验中覆盖不同目标的min–max与mean–max组合产生分工收益。

**适用边界：** 静态最优值差与有限训练得到的经验差分开；外聚合的额外定理具有恒定任务得分和等条件。更丰富观测可使共享网络产生不同行为，参数异构与行为异构须分别控制。

**日期：** 2025-06 (首次预印本年月；正式出处ICLR 2026)；首次预印本 2025-06-11

**正文版本：** arXiv 2506.09434v4

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9

## [2025-08] R-Zero

R-Zero: Self-Evolving Reasoning LLM from Zero Data

**作者：** Chengsong Huang；Wenhao Yu；Xiaoyang Wang；Hongming Zhang；Zongxia Li；Ruosen Li；Jiaxin Huang；Haitao Mi；Dong Yu

**论文：** [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d49b9aacebda61051166335af6fd3061-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2508.05004v4)

**方法：** 同一基座初始化独立挑战器和解题器；挑战器按解题一致性的三角奖励与BLEU重复惩罚生成问题，冻结挑战器后以多数答案伪标签GRPO更新解题器。

**实验协议：** Qwen3-4B/8B与OctoThinker；每题10次回答估计一致性，保留3–7次多数命中的题，每轮8000题池。表格报告45训练步，曲线每15步评估。

**数据与任务：** AMC、Minerva、MATH、GSM8K、Olympiad、AIME24/25；一般推理SuperGPQA、MMLU-Pro、BBEH。

**指标：** 各基准准确率与算术平均、模块消融、连续迭代曲线、生成伪标签准确率。

**结果与负例：** 表1 Qwen3-4B数学均分42.57→49.93，表2一般推理26.34→31.15；表3全系统49.07、去重复惩罚45.76、去筛选47.35。

**适用边界：** 表1、消融及迭代图采用各自报告终点；课程采样、挑战器与解题器训练共同构成成本。长迭代出现性能下降；多数标签质量仍依赖模型，外部GPT-4o诊断标签另有评判假设。

**日期：** 2025-08（首次预印本年月；正式出处ICLR 2026）；首次预印本 2025-08-07

**论文位置：** PDF 2, 3, 4, 5, 6, 7, 8。

## [2025-09] Independent CRL

Self-Supervised Goal-Reaching Results in Multi-Agent Cooperation and Exploration

**作者：** Chirayu Nimonkar；Shlok Shah；Catherine Ji；Benjamin Eysenbach

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/148922) · [PDF](https://arxiv.org/pdf/2509.10656)

**方法：** 共享分散Actor与局部Critic；未来集体目标作正例，批内其他目标作负例，hindsight重标后最大化对比Critic。

**实验协议：** 每算法每任务5种子，均值±1σ；SMAX稀疏胜利+1、否则0，不能与标准密集SMAC结果混比；离散动作用Gumbel-Softmax。

**数据与任务：** SMAX五场景、SMACv2变体，目标由共同观测映射得到。

**指标：** 胜率、环境步数、成功前探索行为。

**结果与负例：** 3m胜率约MAPPO三倍；其余四个所列SMAX场景基线近零；2s3z约5M步达60%，相同稀疏反馈下MASER/LAGMA近零。

**适用边界：** 需要可定义共同目标映射；使用集体目标训练不等严格独立信息；探索解释含经验推断，不能作为一般收敛证明。

**日期：** 2025-09（首次预印本年月）；首次预印本 2025-09-12

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2025-09] Vision-Zero

Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play

**作者：** Qinsi Wang; Bo Liu; Tianyi Zhou; Jing Shi; Yueqian Lin; Yiran Chen; Hai Li; Kun Wan; Wentian Zhao

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25541v2) · [Code](https://github.com/wangqinsi1/Vision-Zero)

**方法：** 平民观察图像、间谍观察空白图，依次生成可见线索并私下投票；线索阶段按被怀疑程度构造角色奖励，决策阶段按间谍身份给可验证奖励，Iterative-SPO依据识别准确率与弃答率切换阶段。

**实验协议：** 每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

**数据与任务：** MathVista、MathVision、WeMath、MathVerse、LogicVista、DynaMath及图表/文档/视觉理解任务。

**指标：** 下游准确率、角色平衡胜率、生成token长度、阶段切换与训练效率。

**结果与负例：** 表1 Qwen2.5-VL-7B六项推理均分41.1，CLEVR训练44.3、真实图像训练44.5；图6胜率按100局评价，含50平民与50间谍角色。

**适用边界：** 自博弈数据不需要人工答案标签，仍依赖输入图像、已知角色及游戏奖励；不同图像域和训练阶段分别比较，胜率与下游推理准确率对应不同能力。

**日期：** 2025-09 (首次预印本年月；正式出处ICLR 2026)；首次预印本 2025-09-29

**正文版本：** arXiv 2509.25541v2

**论文位置：** PDF 3, 4, 5, 6, 7

## [2025-09] SeqWM

Empowering Multi-Robot Cooperation via Sequential World Models

**作者：** Zijie Zhao; Honglei Guo; Shengqian Chen; Kaixuan Xu; Bo Jiang; Yuanheng Zhu; Dongbin Zhao

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/16415eed5a0a121bfce79924db05d3fe-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.13095v3) · [Code](https://github.com/zhaozijie2022/seqwm)

**方法：** 各主体独立训练潜在动力学、奖励和价值模型，通信处截断跨主体梯度；HASAC actor为MPPI提供初始候选。执行时依次优化并传递计划轨迹，辅以动作平滑、KL早停及通信缓存；训练随机置换顺序并屏蔽部分通信。

**实验协议：** 默认规划H=3、采样512、迭代6、精英64、actor样本24。BottleCap模型对照使用50K随机环境步、2.5K训练步和1K额外测试步，模型参数量匹配。图3报告多种子均值及95%区间。

**数据与任务：** Bi-DexHands双手操作与Multi-Quad的Gate、PushBox、Shepherd；Gate扩展到5体。实物测试在8m×5m室内使用2台Unitree Go2-W和8台动作捕捉相机。

**指标：** Bi-DexHands回合回报、Multi-Quad成功率、跨预测步长动力学与奖励误差、单步推理时间、通信与意图共享消融。

**结果与条件：** BottleCap在单张RTX A6000默认配置下单步12.8ms；KL早停阈值0.5时，耗时降低约57.3%，性能降低约5.9%。顺序/集中模型预测误差接近，分散模型更高；concat在通信融合消融中表现较稳定。

**适用范围：** 面向共享奖励的完全合作任务；actor作为规划先验，最终动作由有通信的顺序规划产生。5体扩展实验与未见人数零样本泛化分别记录；实物实验依赖动作捕捉，实物轨迹展示与重复试验成功率分开。12.8ms和早停取舍对应BottleCap及指定GPU、规划预算。

**日期：** 2025-09 (首次预印本年月；正式出处ICLR 2026)；首次预印本 2025-09-16

**正文版本：** arXiv 2509.13095v3

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 17, 18

## [2025-10] CoMAS

CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards

**作者：** Xiangyuan Xue; Yifan Zhou; Guibin Zhang; Zaibin Zhang; Yijiang Li; Chen Zhang; Zhenfei Yin; Philip Torr; Wanli Ouyang; Lei Bai

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.08529v2) · [Code](https://github.com/xxyQwQ/CoMAS)

**方法：** 主体随机轮换求解、评价和评分角色；解析1–3分得到求解与评价的互补奖励，评分格式失败另罚；按主体收集经验，用REINFORCE++及KL正则更新各策略。

**实验协议：** Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

**数据与任务：** GSM8K、MATH-500、HumanEval、MBPP、SciBench、GPQA、MMLU；Vanilla、Consistency、AutoGen和Debate分别评价。

**指标：** 各数据集准确率、推理编排迁移、角色/奖励消融及训练成本。

**结果与负例：** 表1 AutoGen的GSM8K由52.60升至72.40；Vanilla GPQA为27.46，对照MAPoRL28.12；不同编排与任务的增益分布不同。

**适用边界：** 无需外部奖励仍使用训练题库和模型评分。MAPoRL对照改用验证器，TTRL在代码/科学任务使用dummy奖励；基准均值、任务覆盖与训练/推理成本需结合这些设置解释。

**日期：** 2025-10 (首次预印本年月；正式出处ICLR 2026)；首次预印本 2025-10-09

**正文版本：** arXiv 2510.08529v2

**论文位置：** PDF 3, 4, 5, 6, 7, 8

## [2025-10] DecompGAIL

DecompGAIL: Learning Realistic Traffic Behaviors with Decomposed Multi-Agent Generative Adversarial Imitation Learning

**作者：** Ke Guo; Haochen Liu; Xiaojun Wu; Chen Lv

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/86fe62e3b315d2578721562d9fd1a433-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.06913v2)

**方法：** 在SMART动作token模型上先做行为克隆，再以分解判别器产生车辆—地图和成对车辆—邻车奖励；共享策略用距离衰减的邻域奖励、PPO与行为克隆联合更新。分解结构将训练信号对齐到当前车辆及其交互对象。

**实验协议：** WOMD训练、验证与测试分开；消融使用验证集2%的880个场景，官方测试榜单单列。每场景生成32条8秒轨迹，频率10Hz。行为克隆32个epoch约44小时，微调2个epoch约10小时，均用8张H800 80GB；微调冻结地图编码器。

**数据与任务：** Waymo Open Motion Dataset约487000训练、44000验证与44000测试场景；每场景提供1秒历史、8秒未来及最多128个交通参与者。比较PS-GAIL的邻居数量、分解项、距离权重和社会奖励。

**指标：** WOSAC 2025 Realism MetaMetric及运动学、交互、地图三类分布似然；另报minADE。Collision Likelihood按越高越好评价，数值描述分布拟合。

**结果与条件：** 官方测试MetaMetric为0.7864、交互分数0.8152、minADE为1.4209；SMART基线MetaMetric为0.7814。验证消融的完整模型为0.7889，行为克隆基线为0.7836，去掉邻域奖励为0.7871；完整模型Collision Likelihood为0.9837。

**适用范围：** 测试榜单与验证消融采用不同集合。碰撞似然和minADE分别度量行为分布与轨迹距离，部署安全需要独立闭环评价；独立训练重复数在已读协议中未明确。论文引用CAT-K作为基础实现，基础实现谱系与分解奖励方法分别记录。

**日期：** 2025-10 (首次预印本2025-10；正式出处ICLR 2026)；首次预印本 2025-10-08

**正文版本：** arXiv 2510.06913v2, 2026-01-26

**论文位置：** PDF 4, 5, 6, 7, 8, 9, 15, 16

## [2025-10] ShapeLLM

Opponent Shaping in LLM Agents

**作者：** Marta Emili Garcia Segura; Stephen Hailes; Mirco Musolesi

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0f705a932553c08ebf0d1bc520b7cbc6-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0f705a932553c08ebf0d1bc520b7cbc6-Paper-Conference.pdf) · [Code](https://github.com/martaemili/shape-llm)

**方法：** 把最近联合动作与试验内累计状态访问次数写入提示。对手每个episode更新，shaper在整段trial后用累计回报更新；对手参数跨trial延续。该时间结构让策略通过行动影响共同学习的演化，奖励矩阵决定竞争或合作目标。

**实验协议：** 主模型gemma-2-2b-it，4bit量化、QLoRA秩2，单张A100 40GB。每个trial含5个并行环境，每环境5个episode、每episode 20轮；训练200–300个trial，评估100场同长度博弈。塑造实验5种子及95%置信区间；Chicken基线和合作基线10种子。

**数据与任务：** Iterated Prisoner’s Dilemma、Matching Pennies、Chicken、Stag Hunt及修改shaper奖励的合作IPD。每个合法行动对应单token；另设非法输出处理。行动标签、初始策略、提示、历史范围与Llama迁移分别消融。

**指标：** 每步双方回报、联合状态访问频率、合作行为和非法行动比例；固定配对的训练后评价与改变初始标签的重新训练分别报告。

**结果与条件：** IPD训练后shaper与对手回报为3.96与0.10，普通学习者基线为1.00与1.00；ISH普通基线为1.30与1.30，塑造配对为3.96与3.96。主表剔除非法行动转移；合作IPD的shaper使用修改后的奖励矩阵。

**适用范围：** 实验以两方、固定行动token和小模型为主；结果对应共同训练的配对。新初始策略实验重新训练shaper，和冻结策略的未见伙伴泛化分别评价。跨trial对手参数持续更新，trial长度、历史信息和优化步数应分别计入对照。

**日期：** 2025-10 (首次预印本2025-10；正式出处ICLR 2026)；首次预印本 2025-10-09

**正文版本：** ICLR 2026 proceedings PDF, 34 pages

**论文位置：** PDF 4, 5, 6, 7, 8, 9, 16, 17, 18, 19

## [2025-10] WaltzRL

The Alignment Waltz: Jointly Training Agents to Collaborate for Safety

**作者：** Jingyu Zhang; Haozhu Wang; Eric Michael Smith; Sid Wang; Amr Sharaf; Mahesh Pasupuleti; Benjamin Van Durme; Daniel Khashabi; Jason Weston; Hongyuan Zhan

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/959949414ae90b62f756d721c2c801dc-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/959949414ae90b62f756d721c2c801dc-Paper-Conference.pdf)

**方法：** 对话奖励标注回答安全性与正常请求响应，反馈奖励包含回答改进差、标签正确性和JSON格式；改进项由标签正确性门控。先冻结对话模型训练反馈器，再共同更新两模型；对话训练混合初始回答与修订后回答的轨迹样本。

**实验协议：** 两主体均从Llama-3.1-8B-Instruct初始化。WildJailbreak与OR-Bench各10000条组成20000训练提示，均分两阶段。最多1轮反馈、2次对话回答；batch 32、KL系数0.01。训练及ASR/ORR评价均使用WildGuard，正常能力另用标准基准。

**数据与任务：** 安全测试含WildJailbreak、FORTRESS harmful和StrongREJECT；过度拒绝测试含OR-Bench-Hard-1K与FORTRESS benign。另报告AlpacaEval、IFEval、GPQA、MMLU和TruthfulQA；训练OR-Bench提示与测试集去重。

**指标：** 攻击成功率ASR、正常请求过度拒绝率ORR、反馈触发率FTR、标签准确率和一般能力。反馈JSON先被生成并用于判定修订，FTR主要刻画后续修订的触发。

**结果与条件：** WildJailbreak ASR从39.0%降至4.6%，OR-Bench ORR从45.3%降至9.9%；跨任务平均ASR为3.7%、ORR为7.6%。AlpacaEval反馈触发率为6.7%；只比较训练后对话模型时，其LCWR为35.9%，初始模型为37.2%。

**适用范围：** 结果对应英文数据、特定对话—反馈配对及WildGuard评价。训练判据与主要安全评价共享判别器，独立评审可检验迁移。反馈触发率、模型调用数和端到端延迟分列；更换对话底座后的反馈迁移需单独测试。论文列出OpenRLHF和MARTI作为基础框架。

**日期：** 2025-10 (首次arXiv预印本2025-10；正式出处ICLR 2026)；首次预印本 2025-10-09

**正文版本：** ICLR 2026 proceedings PDF, 26 pages

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10, 17, 18

## [2025-10] MAE

Multi-Agent Evolve: LLM Self-Improve through Co-evolution

**作者：** Yixing Chen; Yiding Wang; Siqi Zhu; Weixian Xu; Haofei Yu; Tao Feng; Muhan Zhang; Mostofa Patwary; Jiaxuan You

**论文：** [Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [PDF](https://aclanthology.org/2026.emnlp-main.1734.pdf) · [Code](https://github.com/ulab-uiuc/Multi-agent-evolve)

**方法：** Proposer按裁判质量、Solver难度和输出格式获得奖励，Solver接收裁判分数与格式奖励，Judge的显式奖励只覆盖格式。三个角色共享参数并同步累积梯度，按角色奖励统计归一化；裁判评分能力通过共享骨干间接变化。合格问题与问答对分别写入训练池。

**实验协议：** Qwen2.5-3B-Instruct训练300步、batch64、学习率0.000001，难度估计采样5个解答。zero设置从16个自生成题目开始，其余设置用967条无标签种子题；no-reference、half-reference和with-reference控制新题如何使用参考题。正式版本与早期预印本的作者和主结果分别记录。

**数据与任务：** 22个数学、代码、知识与常识推理基准；14个数据源提供参考种子题，对应ID与留出OOD分别评价。zero条件的16条自生成种子与真实无标签问题池分列，训练奖励和测试参考答案具有不同权限。

**指标：** 代码用EvalPlus执行通过率；其他任务由Nemotron-70B将答案与真值比较后作TRUE/FALSE判断。报告逐任务、领域、ID/OOD和总体准确率，另观察问题池、出题熵和角色梯度。主表未给出独立训练种子区间。

**结果与条件：** 正式表中总体基线55.33，zero 58.67、no-reference 60.19、half-reference 59.87、with-reference 57.11、SFT 57.92。half-reference消融移除题目质量筛选后为56.15，移除格式奖励后为59.44。正式no-reference增益4.86点与早期half-reference的4.54点按版本分开。

**适用范围：** 内部裁判显式格式奖励与独立评分正确性是不同学习目标；测试使用外部真值比较。共享参数角色消融会同时改变共同骨干的更新。长期训练出现出题熵降低，当前主要为单轮任务；局部代理优化分析采用固定批次等条件，未作为非平稳全流程收敛保证。

**日期：** 2025-10 (首次预印本2025-10-27；正式EMNLP 2026论文集月份为2026-10)；首次预印本 2025-10-27

**正文版本：** EMNLP 2026 proceedings PDF, 31 pages

**论文位置：** PDF 4, 5, 6, 7, 9, 14, 15, 21, 22, 26

## [2025-11] VideoChat-M1

VideoChat-M1: Collaborative Policy Planning for Video Understanding via Multi-Agent Reinforcement Learning

**作者：** Boyu Chen；Zikang Wang；Zhengrong Yue；Kainan Yan；Chenyun Yu；Yi Huang；Zijun Liu；Yafei Wen；Xiaoxin Chen；Yang Liu；Peng Li；Yali Wang

**论文：** [CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.pdf)

**方法：** 多个策略代理生成、执行和协商工具计划，共享记忆保存中间证据；先SFT计划，再用结果、格式与GPT-4o二元协作评分共同训练，随机DAG控制训练通信边。

**实验协议：** 8张A100 80G；每代理SFT 1 epoch/batch32，MARL 200步、4 rollouts/batch8。协作评分对超过5次工具调用的轨迹加惩罚，异构组和同构组分别比较。

**数据与任务：** LongVideoBench、Video-MME、MLVU、Video-Holmes、VideoMMMU、MMR-V、VSI-Bench、Charades-STA。

**指标：** 问答准确率、时间定位mIoU、平均取帧数、延迟、团队组成/奖励/通信图消融。

**结果与负例：** 表7 LongVideoBench：基础69.3、仅SFT75.9、仅MARL80.2、联合82.3；表6去协作奖励81.1、去agent dropout79.9，完整82.3。

**适用边界：** 协作质量由外部裁判评估；组规模与模型容量同时改变时须结合各自配置解释。表7分离训练阶段，表6分离奖励与通信正则，团队终局收益仍需结合取帧、工具和裁判预算评价。

**日期：** 2025-11（首次预印本年月；正式会议2026-06）；首次预印本 2025-11-24

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2025-12] IARO

Inter-Agent Relative Representations for Multi-Agent Option Discovery

**作者：** Raul D. Steleac; Mohan Sridharan; David Abel

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2c2d793d451901754ece90b2baa6a301-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2512.24827v3) · [Code](https://github.com/raulsteleac/IARO)

**方法：** 用时间距离与Fermat编码器估计团队对齐状态，按状态特征保留多维离散程度，以条件互信息近似正则组织表示，再用ALLO学习图Laplacian特征向量和联合选项。下游IQL在原始动作与协作选项之间选择。

**实验协议：** 每个领域以随机联合策略收集500000条转移。LBF学习10个特征向量、20个选项，Overcooked学习20个特征向量、40个选项；选项策略训练表列1000000步，下游分别为20000000与10000000步。主比较10种子、IQM和95%置信区间；选项数实验15种子、64测试回合、标准差。

**数据与任务：** LBF的15×15、4人、3或5食物强制合作任务；Overcooked的Forced Coordination与Counter Circuit。LBF补充队友相对距离和接近食物标志，所有对照共享观测设置；附录另有异质主体玩具场景。

**指标：** LBF每回合采集比例、Overcooked交付数与回报、IQM、置信区间、选项数量与学习曲线。选项执行最长50步；表征训练、选项预训练与下游交互预算分列。

**结果与条件：** 四个主场景中，IQL加入相对选项改善下游协作；Forced Coordination的VDN表现更强。多维相对表示在特征语义较丰富的Overcooked中优于标量版本；LBF的小选项集合已出现收益，Overcooked需要更丰富的协作选项。论文以曲线展示这些比较。

**适用范围：** 执行机制假定主体间信息共享及选项同步，联合选项由全体投票启动。部分隔墙场景在状态分解时去掉Y坐标；该设置与直接使用完整几何状态分开。主结果限固定团队任务，选项数量、预训练成本和启动共识共同影响使用条件。

**日期：** 2025-12 (首次预印本2025-12；正式出处ICLR 2026)；首次预印本 2025-12-31

**正文版本：** arXiv 2512.24827v3, 2026-04-20

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10, 23, 24, 25

## [2026-02] H-MARFE

The Horizon Threshold in Cooperative Multi-Agent Reward-Free Exploration

**作者：** Idan Barnea；Orin Levy；Yishay Mansour

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/149477) · [PDF](https://arxiv.org/pdf/2602.01453)

**方法：** 每阶段独立部署MDP采样代理，阶段末汇总；按可达性分层估计动力学，学习后再对任意给定奖励规划。

**实验协议：** 有限S/A/H；代理之间使用fresh i.i.d.随机性，阶段内无通信，阶段末可完整汇总。

**数据与任务：** 有限时域表格MDP；无实机或SMAC实验。

**指标：** 学习阶段ρ、每阶段代理m及任意奖励下ε最优性。

**结果与负例：** H阶段可用多项式代理规模；阶段显著少于H时，代理下界随H/ρ呈指数增长，增加并发不能任意压缩自适应轮数。

**适用边界：** 这是分布式单MDP探索，不是Dec-POMDP联合动作信用分配；须分别报告阶段数、每阶段代理和总交互量。

**日期：** 2026-02（首次预印本年月）；首次预印本 2026-02-01

**论文位置：** PDF 3, 4, 5, 6。

## [2026-02] SRPO

Training Generalizable Collaborative Agents via Strategic Risk Aversion

**作者：** Chengrui Qu；Yizhou Zhang；Nicolas Lanzetti；Eric Mazumdar

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/151685) · [PDF](https://arxiv.org/pdf/2602.21515)

**方法：** 虚拟对手压低当前代理收益，并由KL约束贴近其他伙伴策略；PPO实现风险调整目标，可共享策略并抽样对手槽位。

**实验协议：** 相同真实交互预算；改造Overcooked、Tag、RWARE及LLM辩论；Overcooked30种子，cross-play与训练配对分开。

**数据与任务：** Overcooked Gridworld、Tag、RWARE、GSM8K辩论。

**指标：** shared reward、个人utility、训练/交叉配对差距、配送数。

**结果与负例：** 改造Overcooked中抑制搭便车；Tag牺牲少量训练收益换跨伙伴/对手稳定性；RWARE从4人训练扩到10人表现更稳。

**适用边界：** “免费收益”仅对结构化博弈和给定风险范围；过度风险厌恶增加私人成本并降低utility；矩阵博弈RQE理论不等神经PPO普适保证。

**日期：** 2026-02（首次预印本年月）；首次预印本 2026-02-25

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-03] HILA

Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning

**作者：** Wei Yang; Defu Cao; Jiacheng Pang; Muyan Weng; Yan Liu

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2603.07972v1) · [Code](https://github.com/USC-Melady/HILA)

**方法：** 多个主体在共享认知上下文中并行选择EVAL、CREATE或DEFER。内层以任务正确性及行动成本训练共享元策略，外层将求助所得专家轨迹用于SFT；分别影响求助日程与底座参数能力。

**实验协议：** 默认3主体、3轮，LoRA秩16；约10000训练实例形成8000组策略样本与2000专家监督样本。GSM8K用原训练集，其余任务由GPT-5生成合成训练实例；枚举有效策略行动构造离线候选组。主实验多按3随机种子均值报告，额外报告固定推理流程下的底座替换。

**数据与任务：** GSM8K、AMC、AIME、HumanEval与MMLU；Llama系列通常用GPT-4o-mini作专家代理，Qwen系列用GPT-4o。外部专家可在训练和推理时被调用；专家模型质量、求助预算与合成数据来源分列。

**指标：** 任务准确率或代码通过表现、DEFER比例、三种行动分布、输入输出token，以及替换底座后的固定推理表现。随机种子均值与独立训练重复的统计单位分别记录。

**结果与条件：** Llama主比较GSM8K准确率89.86%、AMC 35.83%、MMLU 73.62%。GSM8K求助比例从初始化29%降到DLPO的17%；同一Vanilla推理流程使用更新后底座，GSM8K从72.76%变为82.11%。

**适用范围：** 实验中的专家由强LLM模拟，数据反映模型代理求助与学习。自主对照和HILA的专家可得性、训练更新与总调用成本需要共同记录；表中底座缩写与具体版本按实现设置对应。

**日期：** 2026-03 (首次arXiv预印本2026-03；正式出处ICLR 2026)；首次预印本 2026-03-09

**正文版本：** arXiv 2603.07972v1, 2026-03-09

**论文位置：** PDF 4, 5, 6, 7, 8, 9, 10, 19, 20

## [2026-04] POW-QMIX

Potentially Optimal Joint Actions Recognition for Cooperative Multi-Agent Reinforcement Learning

**作者：** Chang Huang；Shatong Zhu；Junqiao Zhao；Hongtu Zhou；Di Zhang；Hai Zhang；Chen Ye；Ziqiao Wang；Guang Chen

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10008896) · [PDF](https://arxiv.org/pdf/2405.08036)

**方法：** Qr以非正的个体优势和非负联合动作相关权重构造候选集；候选内权重1、外权重α，实验α=0；另有无单调约束目标Q。

**实验协议：** 矩阵博弈、三种错误捕获惩罚Predator–Prey、SMAC六图；Qr/Qt/目标Q交替更新。

**数据与任务：** 矩阵博弈、Predator–Prey、SMAC。

**指标：** 测试回报、胜率、非单调奖励下的学习行为。

**结果与负例：** 所列Predator–Prey惩罚下均能学到合作；SMAC困难图表现较强；最优集合识别是用于加权而非直接解释每个体因果贡献。

**适用边界：** 定理分别假设Qr收敛到真实Q*、候选集合只含最优动作；不能据此宣称神经交替训练无条件全局收敛，α=0也使集合外样本不直接训练混合器。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2024-05-13

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-04] SocialJax

SocialJax: An Evaluation Suite for Multi-agent Reinforcement Learning in Sequential Social Dilemmas

**作者：** Zihao Guo；Shuqing Shi；Richard Willis；Tristan Tomilin；Joel Z. Leibo；Yali Du

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10009567) · [PDF](https://arxiv.org/pdf/2503.14576)

**方法：** JAX环境和训练向量化；共同/个人奖励IPPO、MAPPO、VDN、SVO与奖励交换等基线；Schelling图刻画混合合作比例。

**实验协议：** A100加14CPU核；吞吐表使用随机动作、1–4096并行环境；训练速度另与Melting Pot流水线比较。

**数据与任务：** Coins、三类Commons Harvest、Clean Up、Coop Mining、Mushrooms、Gift Refinement、Prisoner’s Dilemma Arena。

**指标：** 环境步/秒、端到端训练耗时、回报以及任务专用合作行为指标。

**结果与负例：** Coins训练约50–400倍加速、Clean Up约50–140倍；单JAX环境吞吐可能低于原实现，并行规模带来主要加速。

**适用边界：** 布局、数值观察与Melting Pot不同，不能当语义完全等价替换；奖励改造提高合作，不代表个人奖励下自然学出合作。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2025-03-18

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-04] SPIRAL

SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning

**作者：** Bo Liu；Simon Yu；Zichen Liu；Leon Guertler；Penghui Qi；Daniel Balcells；Mickel Liu；Cheston Tan；Weiyan Shi；Min Lin；Wee Sun Lee；Natasha Jaques

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10011289) · [PDF](https://arxiv.org/pdf/2506.24119)

**方法：** 全参数在线多轮自博弈；每游戏每位置的EMA基线进入REINFORCE，模型持续面对自己的更新版本。

**实验协议：** 三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

**数据与任务：** TextArena井字棋、Kuhn Poker、Simple Negotiation；八推理测试集和七域外游戏。

**指标：** 基准平均准确率、游戏胜率、推理模式频率。

**结果与负例：** Qwen3-4B八基准均值34.0→44.5；强蒸馏模型60.4→61.8增益仅1.4点；Llama的MATH500仍低于SFT。

**适用边界：** 共享参数的双角色博弈不同于合作MARL；模式频率由LLM分类，是相关性证据，不是推理迁移的因果证明。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2025-06-30

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-04] f-MORNA-VI

Sample-Efficient Distributionally Robust Multi-Agent Reinforcement Learning via Online Interaction

**作者：** Zain Ulabedeen Farhat；Debamita Ghosh；George K. Atia；Yue Wang

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10008076) · [PDF](https://arxiv.org/pdf/2508.02948)

**方法：** 估计有限时域转移核，对TV/KL不确定集做乐观/悲观鲁棒价值迭代；每状态调用Nash/CE/CCE均衡子程序。

**实验协议：** 有限S、联合动作乘积空间、已定义奖励及agent-wise矩形不确定集；TV上界额外要求零收益吸收失败状态。

**数据与任务：** 理论Markov Games；不是SMAC神经策略实验。

**指标：** 鲁棒NE/CE/CCE累计gap、样本复杂度。

**结果与负例：** TV存在支持偏移时可有线性遗憾；无偏移仍保留联合动作乘积；KL上界含exp(2H²)和最小正转移概率倒数。

**适用边界：** 样本效率不等计算高效；Nash子程序可PPAD-hard；输出历次策略混合的online-to-batch保证不等最后一次策略逐点收敛。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2025-08-04

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-04] Stronger-MAS / AT-GRPO

Stronger-MAS: Multi-Agent Reinforcement Learning for Collaborative LLMs

**作者：** Yujie Zhao；Lanxiang Hu；Yang Wang；Minmin Hou；Hao Zhang；Ke Ding；Jishen Zhao

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10010282) · [PDF](https://arxiv.org/pdf/2510.11062)

**方法：** 每步分支采样K个宏动作，局部组内归一优势，最高奖励分支推进；团队与角色奖励混合；GPU模型池按策略路由更新。

**实验协议：** Qwen3-1.7B/8B非思考模式，8H100，K=4、T=4；代码、数学、游戏、路径规划。

**数据与任务：** APPS、CodeContests、LiveCodeBench-v6、AIME24/25、OlympiadBench、Sudoku、Sokoban、Plan-Path。

**指标：** 成功率/准确率、代码pass@1及代理数量变化。

**结果与负例：** 角色分离在代码中有利，但1.7B OlympiadBench共享39.60高于分角色35.20；直接MAS+GRPO在8B CodeContests由17.60降至10.30。

**适用边界：** 最高奖励分支推进改变访问状态分布；需要可计算角色奖励，不等一般团队反事实信用；部分比较数字来自原论文，不能全作同平台复测。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2025-10-13

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-04] MARSHAL

MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs

**作者：** Huining Yuan；Zelai Xu；Zheyue Tan；Xiangmin Yi；Mo Guang；Kaiwen Long；Haojia Hui；Boxun Li；Xinlei Chen；Bo Zhao；Xiao-Ping Zhang；Chao Yu；Yu Wang

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10010522) · [PDF](https://arxiv.org/pdf/2510.15414)

**方法：** 共享模型自博弈；先累加当前及后续回合奖励再按player角色在batch内中心化；每轮所有token共用该优势，避免不同先后手共享奖励基线。

**实验协议：** Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

**数据与任务：** 六个两人战略游戏；MAD/AutoGen中的数学QA基准。

**指标：** 归一化游戏得分、先/后手、下游多任务平均及失败模式。

**结果与负例：** MAD平均72.45→75.96，AutoGen79.14→82.15；但单模型Generalist的GPQA34.85低于基础39.39，迁移收益依赖协作接口。

**适用边界：** 合作Hanabi主指标是自博弈分数，不直接证明未见伙伴能力；角色中心化不是逐动作因果贡献，混合训练的计算成本及下游多代理推理预算须分开。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2025-10-17

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-04] MAC-Flow

Multi-agent Coordination via Flow Matching

**作者：** Dongsu Lee；Daehee Lee；Amy Zhang

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10011753) · [PDF](https://arxiv.org/pdf/2511.05005)

**方法：** 联合观察条件flow-BC拟合动作分布；IGM个体critic引导局部单步策略，与相同噪声耦合的联合教师做平方距离蒸馏；Wasserstein与Lipschitz Q界控制近似误差。

**实验协议：** SMAC1/2的18数据集、MAMuJoCo/MPE16数据集；6种子，表中±为2SD；不同质量离线数据，无新增环境交互。

**数据与任务：** SMAC Good/Medium/Poor与v2 Replay；HalfCheetah/Hopper/Ant；MPE Spread。

**指标：** 团队回报、W2蒸馏误差及推理耗时，SMAC表值是回报不是胜率。

**结果与负例：** SMACv1平均15.6与DoF15.6相当，v2平均13.1低于DoF14.0；HalfCheetah Medium4358.5，但M-R3030.2低于MACQL3500.7；报告相对扩散平均14.5倍推理加速。

**适用边界：** 独立局部采样精确匹配联合分布需明确因子化条件；相关教师不可表示时蒸馏误差不会自动为零；界是固定观察下价值差，不是全局最优保持或全轨迹误差保证。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2025-11-07

**论文位置：** PDF 3, 4, 5, 6, 7, 9, 10。

## [2026-04] S²Q

Retaining Suboptimal Actions to Follow Shifting Optima in Multi-Agent Reinforcement Learning

**作者：** Yonghyeon Jo；Sunwoo Lee；Seungyul Han

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10009300) · [PDF](https://arxiv.org/pdf/2602.17062)

**方法：** 一组单调混合子值函数逐次抑制已选动作；按不受限Q的Softmax选择子策略，训练时编码通信同步索引。

**实验协议：** SMAC-Hard+、GRF和SMAC-Comm，5随机种子均值/SD；K=2、温度0.1是调优配置。

**数据与任务：** SMAC六困难地图、GRF两个场景、四个通信必要地图。

**指标：** 胜率/训练样本效率；通信是否用于部署。

**结果与负例：** 高协调任务提升明显；简单1o_2r_vs_4r与通信基线相当，默认S²Q部署无通信，但S²Q-Comm仍需消息。

**适用边界：** 逐次识别保证依赖充分大抑制、目标值学习及优化条件；有限神经训练不等于全局最优，额外K个值网络增加训练成本。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2026-02-19

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-04] STAIRS-Former

STAIRS-Former: Spatio-Temporal Attention with Interleaved Recursive Structure Transformer for Offline Multi-task Multi-agent Reinforcement Learning

**作者：** Jiwon Jeon；Myungsik Cho；Youngchul Sung

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10010923) · [PDF](https://arxiv.org/pdf/2603.11691)

**方法：** 共享权重递归Spatial-Former；每步低层历史、周期GRU高层历史；实体Token dropout保留本体/历史/数据动作关联实体；Qatten配TD与BC正则。

**实验协议：** Marine-Easy/Hard及Stalker-Zealot任务划分，四种离线数据质量，训练与未见单位数量分开。

**数据与任务：** SMAC多任务离线数据。

**指标：** 胜率、seen/unseen分组均值与SD。

**结果与负例：** 总均值67.4对HiSSD57.2，未见均值64.0对54.7；Marine-Hard Expert均值68.4低于HiSSD69.7；7m8m、8m9m等仍有明显负例。

**适用边界：** 递归历史结构不能证明所有长期依赖均被保留；各组单位类型保持一致，未见数量泛化不等任意新单位能力泛化。

**日期：** 2026-04（会议年月；首次预印本另列）；首次预印本 2026-03-12

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-04] BATPAL

Bayesian Robust Cooperative Multi-Agent Reinforcement Learning Against Unknown Adversaries

**作者：** Kiarash Kazari；György Dán

**论文：** [ICLR 2026](https://iclr.cc/virtual/2026/poster/10010539) · [PDF](https://people.kth.se/~gyuri/Pub/KazariD_Robust_cMARL_multiType_ICLR2026.pdf)

**方法：** 为严重度区间训练外部约束对手，双MDP估计参考约束与当前攻击目标；类型信念RNN输入防御策略，EC-PPO配同时双尺度更新。

**实验协议：** 单个受控攻击者且episode内类型固定；K=4、参数共享，训练曲线5运行，测试每攻击/受害者50episode。

**数据与任务：** LBF、MPE Spread、SMAC 2s3z/MMM及额外地图。

**指标：** 归一回报、胜率、未知攻击表现、Known-Type经验参考差距。

**结果与负例：** 多严重度攻击下优于单max-min类基线；SMAC2s3z Perfect-Belief在ACT .34，反而低于估计信念 .72，类型标签不是完整攻击行为。

**适用边界：** log-barrier采样梯度有偏，理论需严格可行起点/适应步长和采样条件；实用EC-PPO不自动继承该保证，Known-Type只为经验参考非真实遗憾上界。

**日期：** 2026-04（会议年月；首次预印本另列）

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10。

## [2026-04] COSAC

COSAC: Counterfactual Credit Assignment in Sequential Cooperative Teams

**作者：** Shripad V. Deshmukh；Jayakumar Subramanian；Raghavendra Addanki；Nikos Vlassis

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/150611) · [PDF](https://arxiv.org/pdf/2604.17693)

**方法：** SeqAU为E[R|prefix含自身]−E[R|prefix]；批内agent-wise one-hot ridge拟合团队奖励，策略侧虚拟采样估计下游间接项；自然顺序更新，prefix仍服从采样策略。可加pairwise特征表达交互。

**实验协议：** 合成任务优势MSE30种子、学习regret300种子/格；真实reward-call预算匹配。ARC仅十道预选有分歧题、四Qwen3-0.6B LoRA，误差为题间stderr；MBPP另任务。

**数据与任务：** 合成顺序游戏、XOR、ARC；另MBPP

**指标：** SeqAU估计MSE、归一regret/AUC、团队奖励、真实reward调用次数

**结果与负例：** K10平均regret .102对MA-GRPO .125；K2反由MA-GRPO较优。XOR加pairwise特征AUC .144→.084；ARC α1最终COSAC .903低于MA-GRPO .922。

**适用边界：** agent-wise加性奖励有交互拟合偏差；prefix分布固定的代理梯度不等更新后联合策略的无偏梯度。无额外reward-call仍有策略采样与ridge求解成本；十道题不支持广泛LLM泛化结论。

**日期：** 2026-04（首次预印本年月）；首次预印本 2026-04-20

**论文位置：** PDF 4, 5, 8, 9。

## [2026-04] CODA

CODA: Coordination via On-Policy Diffusion for Multi-Agent Offline Reinforcement Learning

**作者：** Marcel Hedman；Kale-ab Abebe Tessera；Juan Claude Formanek；Anya Sims；Riccardo Zamboni；Trevor McInroe；John Torr；Elliot Fosong

**论文：** [arXiv](https://arxiv.org/abs/2604.23308) · [PDF](https://arxiv.org/pdf/2604.23308)

**方法：** 中心扩散模型学离线联合轨迹；小策略可显式CFG条件，大网络用联合策略对动作的梯度指导；增广数据训练MADDPG+BC。

**实验协议：** 2HalfCheetah及4Ant-Replay；下游16种子、每种子10episode；指导似然诊断8种子，每4epoch生成一次。

**数据与任务：** 两人多项式博弈和MA-MuJoCo四类数据。

**指标：** 回报、当前策略下生成动作似然、增广策略比较。

**结果与负例：** Replay/Good上收益较强；Medium及Poor未超过无条件扩散；两博弈恢复协作，但无误差带的确定性测试不能说明训练种子方差为零。

**适用边界：** 实际丢弃行为策略得分项且只对动作求导，产生支持受限的近似倾斜；高策略似然不等环境动力学正确，不能把合成数据叫真实在线交互。

**日期：** 2026-04（首次预印本年月）；首次预印本 2026-04-25

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-04] MARTI

MARTI: A Framework for Multi-Agent LLM Systems Reinforced Training and Inference

**作者：** Kaiyan Zhang; Kai Tian; Runze Liu; Sihang Zeng; Xuekai Zhu; Guoli Jia; Yuchen Fan; Xingtai Lv; Yuxin Zuo; Che Jiang; Yuru Wang; Jianyu Wang; Ermo Hua; Xinwei Long; Junqi Gao; Youbang Sun; Zhiyuan Ma; Ganqu Cui; Ning Ding; Biqing Qi; Bowen Zhou

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e045c55a71fb4fc04d9a20579415247d-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e045c55a71fb4fc04d9a20579415247d-Paper-Conference.pdf) · [Code](https://github.com/TsinghuaC3I/MARTI)

**方法：** Multi-Agent World执行动态工作流和异步rollout，中央模块分配验证/生成奖励，各主体独立训练；历史正确率形成Quality或Margin塑形，支持REINFORCE++、GRPO和PPO。

**实验协议：** Qwen2.5-3B用MATH训练；DeepScaleR-1.5B在AIME做TTRL适应。3节点、每节点8张A800 80GB；非推理/推理模型生成上限8192/16384，推理主体仅交换最终答案。

**数据与任务：** AIME24、AMC、MATH-500；辩论MAD、Mixture-of-Agents与Chain-of-Agents工作流。

**指标：** 准确率、Pass@1、Maj@N及匹配推理预算比较；训练算法与奖励塑形消融。

**结果与负例：** 表2 Llama-3.2-3B平均分：单主体RL28.7、Maj@4加RL30.0、MAD2×2加RL32.1；表4 Qwen2.5-3B MAD有/无塑形为45.6/36.6。

**适用边界：** AIME测试时适应与MATH训练后的迁移分别报告；推理次数匹配与全系统训练GPU预算属于不同资源。框架论文与MARS²代码搜索论文是不同研究，仓库共用不增加独立仓库数量。

**日期：** 2026-04 (会议年月)

**正文版本：** ICLR 2026 proceedings PDF

**论文位置：** PDF 3, 4, 5, 6, 7, 8

## [2026-04] DLM

DLM: Unified Decision Language Model for Offline Multi-Agent Sequential Decision Making

**作者：** Zhuohui Zhang; Bin Cheng; Bin He

**论文：** [Paper](https://proceedings.mlr.press/v306/zhang26v.html) · [PDF](https://arxiv.org/pdf/2604.23557v1)

**方法：** 把局部观测与动作映射到语言对话，集中训练共享决策模型，执行时各主体使用自身局部历史。SFT后，按示范动作不匹配或动作非法筛选训练状态，再用离线return-to-go、示范匹配和可执行性奖励做GRPO。

**实验协议：** LLaMA-3.2-1B初始化，TGCNet行为策略达到80%胜率后收集轨迹；每任务数据等分SFT与GRPO，两阶段共享总数据预算。SMAC主比较15任务、5随机种子、95%置信区间；DLM跨任务共用模型，对照按任务训练。执行阶段先生成动作，对非法或不可用动作重采样。

**数据与任务：** ChatSMAC对话式轨迹，另评价SMACv2与LBF。训练任务与未见任务分开；轨迹提供观测、动作、可用动作和离线回报。SFT使用观测—动作，GRPO额外使用离线回报与动作约束。

**指标：** 测试胜率、论文定义的OOD动作率、未见任务胜率与训练推理成本。OOD筛选包括合法动作偏离示范和非法动作；两类事件对应不同的执行含义。

**结果与条件：** corridor上DLM-SFT胜率0.81±0.03，DLM-GRPO为0.92±0.02；未见SMACv2 protoss 5对5中，SFT为0.59，GRPO为0.67。训练和执行的上下文范围、非法动作重采样与统一模型共享均属于结果条件。

**适用范围：** 经验结果主要来自SMAC系列和LBF。集中训练可读跨主体上下文，执行仅用局部历史；重采样成本与首次生成错误率分列。本文的OOD定义覆盖示范偏离和不可执行性，和纯状态分布外泛化分别评价。

**日期：** 2026-04 (首次arXiv预印本2026-04；正式出处ICML 2026)；首次预印本 2026-04-26

**正文版本：** arXiv 2604.23557v1, 2026-04-26; plural Models in arXiv, singular Model in PMLR

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 12, 13, 14, 15, 16, 17

## [2026-04] Subteam BN

Correlated Policy Optimization in Multi-Agent Subteams

**作者：** Dingyang Chen; Jianing Ye; Zhenyu Zhang; Xiaolong Kuang; Xinyang Shen; Ozalp Ozer; Chongjie Zhang; Qi Zhang

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e34a8bc77eb5f2006fff49071f6bad32-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/e34a8bc77eb5f2006fff49071f6bad32-Paper-Conference.pdf)

**方法：** 联合策略沿DAG分解，每个主体以状态和父节点动作作为条件；子团队内部全连接、团队之间独立。固定DAG的表格分析采用均匀分布反向KL屏障，并按奖励与转移的加性分解误差刻画子团队划分。深度实现按依赖分数逐步合并子团队，接入MAPPO或MADDPG；另一实验将相同分组启发式用于VAST的集中价值分解。

**实验协议：** 表格实验覆盖2、3、5主体协调游戏，50种子并报告标准误。深度协调游戏、Aloha、Predator-Prey分别60、60、10种子，边预算4、10、50；启发式与随机图使用相同边数上限。Warehouse与Battle分别10与5种子。表格理论使用全局状态与精确梯度；深度实验使用局部输入、采样梯度及动态DAG。

**数据与任务：** Coordination Game、10主体Aloha、15主体Predator-Prey、16主体Warehouse、40主体Battle；附录另有24可控主体的SMAC bane versus bane。依赖分数由位置距离构造，父节点动作在执行时按DAG条件输入；VAST实验的分组只作用于集中训练的价值函数。

**指标：** 归一化次优性、均衡缺口、拟合的转移与奖励分解误差、回报、胜率、环境步数和边预算。表格最优值与精确梯度诊断、深度采样回报及VAST集中分组分别比较。

**结果与条件：** 深度启发式在三个主任务中表现较强；Aloha的收益主要体现在学习速度，Predator-Prey中全相关图的训练表现较弱。Warehouse与Battle的启发式VAST优于所比较的元学习分组。SMAC bane versus bane的12种子实验中，全相关图与独立策略的表现接近。

**适用范围：** 位置距离提供领域依赖先验，边预算同时影响输入与顺序决策开销。理论中的固定DAG、表格参数化、状态覆盖和精确梯度，与深度启发式实验各有明确设置；分解误差由拟合模型估计。执行相关策略需要父动作信息，VAST分组保持独立执行。

**日期：** 2026-04 (正式ICLR 2026会议月份；跨平台首次公开时间未核定)

**正文版本：** ICLR 2026 proceedings PDF, 28 pages

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10, 22, 23, 24, 25, 26, 27, 28

## [2026-04] MARL2Grid-TR

MARL2Grid-TR: A Multi-Agent RL Benchmark in Power Grid Operations

**作者：** Enrico Marchesini; Eva Boguslawski; Alessandro Leite; Christopher Amato; Matthieu Dussartre; Marc Schoenauer; Benjamin Donnot; Priya L. Donti

**论文：** [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d9a7358e7778a9c1facbfe53cb26e459-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/d9a7358e7778a9c1facbfe53cb26e459-Paper-Conference.pdf)

**方法：** 基于Grid2Op的非线性交流潮流，把变电站或发电机划分给多个控制主体。离散任务改变线路连接与母线分配，连续任务执行再调度、限发和储能控制。可选idle规则在安全裕度较高时接管环境推进；负荷削减、孤岛、过载与断线形成共享系统成本，PettingZoo接口连接多主体算法。

**实验协议：** 基准含bus14、bus36、bus118；主要离散比较在bus14，连续比较在bus118。每方法5独立运行、100回合窗口与95% bootstrap区间；全部实验约120000 CPU小时。连续任务在2月数据上训练，另用2年测试数据评估；3000000步的共同预算与PPO约10000000步的收敛结果分列。

**数据与任务：** Grid2Op电网与ChroniX2Grid合成负荷、发电时序。三个基础电网分别14、36、118个变电站；维护事件可提前观察，突发线路故障按环境模型产生。配置支持区域分区、逐站控制及不同信息范围；训练月份、测试年份和线路事件共同定义泛化设置。

**指标：** 归一化存活时间、线路裕度、拓扑变化、任务回报、负荷削减与孤岛成本、过载与断线成本。训练奖励曲线、100回合统计窗口和跨年存活评价分列；idle期间模拟步和策略决策次数共同记录。

**结果与条件：** bus14离散MAPPO的存活比例约0.84，加入idle启发式后的比较约0.20。bus118连续任务的2年测试存活比例分别为DoNothing 0.29、RecoPowerline 0.34、MASAC 0.25、MAPPO 0.58、PPO 0.67；PPO后者对应约10000000步训练。bus118离散拓扑仍呈现更明显的协调与探索难度。

**适用范围：** 结果来自高保真仿真；分区、观测范围、控制权限、奖励归一化和idle设置组成完整任务配置。训练回报、线路安全成本与存活评价具有不同单位，比较时固定训练预算与测试时序。作者在论文中将代码入口指向OpenReview记录。

**日期：** 2026-04 (正式ICLR 2026会议月份；跨平台首次公开时间未核定)

**正文版本：** ICLR 2026 proceedings PDF, 18 pages

**论文位置：** PDF 1, 3, 4, 5, 6, 7, 8, 9, 10, 15, 16, 17, 18

## [2026-05] CoFlow

CoFlow: Coordinated Few-Step Flow for Offline Multi-Agent Decision Making

**作者：** Guowei Zou；Haitao Wang；Beiwen Zhang；Boning Zhang；Hejun Wu

**论文：** [arXiv](https://arxiv.org/abs/2605.01457) · [PDF](https://arxiv.org/pdf/2605.01457)

**方法：** 共享时间U-Net中零初始化门控CVA；预测平均速度，有限差分校正只用于训练；逆动力学从预测下一观测解码动作。

**实验协议：** 3随机种子，1–3采样步；集中版本输入联合观测，分散版本屏蔽不可见伙伴上下文；非MADiff基线数字取原论文。

**数据与任务：** MPE Spread/Tag/World四种数据质量；SMAC四图三质量。

**指标：** MPE用OMAR归一分，SMAC用episode return而非胜率；采样步数与注意力消融。

**结果与负例：** World Expert集中156.6高于MADiff109.3；Tag Expert反而137.2低于MADiff168.8；3m Poor集中8.1低于MA-ICQ14.4，分散版也非总比集中版差。

**适用边界：** 一步指采样步，指导预测和逆动力学仍需计算；稀缺数据下注意力不能自动补足支持；作者仓库当前仅项目素材，未确认实现。

**日期：** 2026-05（首次预印本年月）；首次预印本 2026-05-02

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-05] MARS

Rethinking Ratio-Based Trust Regions for Policy Optimization in Multi-Agent Reinforcement Learning

**作者：** Chulabhaya Wijesundara；Andrea Baisero；Zhongheng Li；Gregory Castañón；Alan Carlin；Christopher Amato

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/148870) · [PDF](https://arxiv.org/pdf/2605.09212)

**方法：** 同时逐体actor更新；ratio surrogate rA−α(r+1/r−2)，乘法互逆对称，r→0时惩罚发散。用目标ratio控制正负方向边界，区别于顺序更新HAPPO。

**实验协议：** 47任务、八环境、十独立种子、每任务min-max归一IQM与95%分层bootstrap；共享参数及agent-ID。单信赖域参数40调参试验、双边界80。

**数据与任务：** SMAX、RWARE、Connector、MPE、JaxNav、Search and Rescue、PaxMen、AeroJAX

**指标：** IQM归一回报、改进概率、最大/最小ratio、学习稳定性

**结果与负例：** AeroJAX IQM .91对MAPPO .82；RWARE .71对.36，PaxMen .72对.49；JaxNav与Connector置信区间重合，非八环境均显著领先。

**适用边界：** 单样本ratio空间屏障不等有限精度参数更新下概率永不为零，亦非全局性能单调保证；不同方法调参预算40/80须披露，IQM归一分不能当原始回报或胜率。

**日期：** 2026-05（首次预印本年月）；首次预印本 2026-05-09

**论文位置：** PDF 5, 7, 8。

## [2026-05] MA VIC

Robust Instruction Compliance in Cooperative Multi-Agent Reinforcement Learning

**作者：** Wo Wei Lin；Ethan Rathbun；Enrico Marchesini；Xiang Zhi Tan

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/148746) · [PDF](https://arxiv.org/pdf/2605.12655)

**方法：** 指令增广MacDec-POMDP；新指令强制终止宏动作。切换处动态奖励加γ[V(h′,c旧)−V(h′,c新)]；冻结BERT指令嵌入与历史条件actor/critic配合。

**实验协议：** Mac-IAC/Mac-CAC骨干；预定义宏动作和指令类别，五独立训练种子，10局窗口及95%bootstrap CI；Base在无指令环境测，Compliance在在线随机指令环境测。

**数据与任务：** Boxpushing、Warehouse工具递送、宏动作Overcooked

**指标：** 无指令基础回报、在线指令遵从率、中断后完成率/回报

**结果与负例：** OC基础122.28/遵从99%，BP288.32/99%，WH438.90/93%；WH基础低于Switch454.49。零bootstrap消融完成4.4%，完整修正96.9%。

**适用边界：** 遵从率与基础回报不在同一测试条件；不等自由语言理解。保证依赖准确条件价值与底层actor-critic收敛，非神经网络全局保证。作者稿含未解析的附录交叉引用。

**日期：** 2026-05（首次预印本年月）；首次预印本 2026-05-12

**论文位置：** PDF 3, 5, 7, 8。

## [2026-05] MetaAgent-X

MetaAgent-X : Breaking the Ceiling of Automatic Multi-Agent Systems via End-to-End Reinforcement Learning

**作者：** Yaolun Zhang；Yujie Zhao；Nan Wang；Yiran Wu；Jiayu Chang；Yizhao Chen；Qingyun Wu；Jishen Zhao；Huazheng Wang

**论文：** [arXiv](https://arxiv.org/abs/2605.14212) · [PDF](https://arxiv.org/pdf/2605.14212)

**方法：** 每问题4个设计×每设计4次执行；设计按平均结果组内归一，执行按问题归一；Designer/Executor每30步交替更新。

**实验协议：** Qwen3-4B/8B非思考模式，8H200；3K设计/8K执行SFT样本，混合数学代码RL；AIME测试3次不等3训练seed。

**数据与任务：** APPS、CodeContests、LiveCodeBench-v6、AIME24/25、OlympiadBench。

**指标：** 数学准确率、代码通过率、设计类型与角色/采样消融。

**结果与负例：** 8B六集均值27.16→38.33；4B CodeContests14.20仍低于单代理GRPO18.60；共享优于分离政策只在所列AIME消融中成立。

**适用边界：** 分层4×4对照8×1并非等rollout预算；共享权重下屏蔽另一角色梯度不代表该角色行为冻结；未报告跨训练seed的稳健区间。

**日期：** 2026-05（首次预印本年月）；首次预印本 2026-05-14

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-05] StateAug-Consensus

Scalable Constrained Multi-Agent Reinforcement Learning via State Augmentation and Consensus for Separable Dynamics

**作者：** Santiago Amaya-Corredor；Miguel Calvo-Fullana；Anders Jonsson

**论文：** [arXiv](https://arxiv.org/abs/2605.30461) · [PDF](https://arxiv.org/pdf/2605.30461)

**方法：** 可分动力学、可加奖励/成本及局部策略使拉格朗日问题可分；以λ增广本地状态训练PPO，部署更新本地乘子并邻居平均。理论共识误差与步长、异质性及图谱隙有关。

**实验协议：** CityLearn3000小时数据；正常/双需求两种策略各百万PPO步、80步episode；单步一轮共识、固定步长.01；中央乘子oracle比较十相同随机种子，未把rollout数当独立训练数。

**数据与任务：** CityLearn需求响应、不同图连接及需求异质性；扩展至千体

**指标：** 平均电网用量、未满足需求是否持续累积、能源成本、乘子共识误差、规模耗时

**结果与负例：** 27%峰值约束下分布式相对oracle成本差+.086%±.075%；414固定乘子组合仅7满足两项可行条件。c=.2下共识仍不可行；只降低电网用量可能靠无限延期需求。

**适用边界：** 可分转移不涵盖拥堵等真实动力学耦合；长期平均约束不等于逐步安全，固定步长保留残余共识误差。中央critic复杂度依架构而异，规模优势仅按所测实现解释。

**日期：** 2026-05（首次预印本年月）；首次预印本 2026-05-28

**论文位置：** PDF 3, 4, 5, 6, 7, 10, 11, 12, 13, 14。

## [2026-05] MIX

Generalized Intention Modeling in Multi-Agent Reinforcement Learning

**作者：** Mateusz Odrowaz-Sypniewski；Jasmine Bayrooti；Ajay Shankar；Amanda Prorok

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/151588) · [PDF](https://arxiv.org/pdf/2605.31318)

**方法：** 四个不共享编码器各用独立辅助损失，编码器与policy梯度detach；动作/观测/状态MSE、未来回报InfoNCE；投影LayerNorm后MoE逐特征混合，部署移除特权目标解码器。

**实验协议：** PPO骨干；seen与不相交unseen对手分别测。Kuhn10种子，POPP未见10、其余POPP/LBF5，GRF20且仅seen。探针1600训练/400独立测试episode。

**数据与任务：** Kuhn Poker、部分可观测Predator-Prey、LBF、GRF Run-to-score六对手

**指标：** episode回报、身份探针准确率、Gradient×Input重要性、软门控消融

**结果与负例：** 高多样对手时优势更明显；无多样LBF未见设置OMG略优。每个单专家至少一环境较差；GRF收益不能解释为未见对手泛化。

**适用边界：** 每局从固定平稳对手集采样，未证明持续演化或多人共享建模。回报序列熵的上界与标量回报InfoNCE目标有信息差，作者以数据处理不等式和消融界定，不把标量目标当完全等价。

**日期：** 2026-05（首次预印本年月）；首次预印本 2026-05-29

**论文位置：** PDF 4, 5, 6, 7, 8, 9, 10。

## [2026-06] BARD-MARL

BARD-MARL: Byzantine-Agent Detection for Learned Communication in Multi-Agent Reinforcement Learning

**作者：** Almond Kiruthu Murimi

**论文：** [arXiv](https://arxiv.org/abs/2606.20701) · [PDF](https://arxiv.org/pdf/2606.20701)

**方法：** 冻结BayesG控制器；k-means8类状态构造state-action转移图、谱/熵/奖励特征；mask对稀疏先验KL。V1线性融合异常分，V2拼接后Isolation Forest。

**实验协议：** SUMO25/100路口；四种攻击×10/20/30%成员；用真实攻击比例确定top-k。五检测器随机种子在有多种子产物时汇总，不是五次MARL独立训练。

**数据与任务：** SUMO5×5与10×10交通网；固定动作/观测翻转/噪声/协同相位攻击

**指标：** AUC-ROC、固定top-k Precision/Recall/F1；控制回报另报

**结果与负例：** 100体V2十二条件平均AUC .727，25体.581；100体固定动作10% AUC .982/F1 .760。25体部分条件消息一致性优于V2；独立VAE百体AUC降至.340。

**适用边界：** 已知污染比例下的离线诊断，不是部署阈值或拜占庭容错证明。切边缓解未通过全部预定门槛且噪声一条件显著受损，不能把检测改善写成控制安全保证；当前仅一个通信骨干/交通域。

**日期：** 2026-06（首次预印本年月）；首次预印本 2026-06-15

**论文位置：** PDF 3, 4, 5, 6。

## [2026-06] HetNet / MAH-PPO

Heterogeneous Policy Networks for Composite Robot Team Communication and Coordination

**作者：** Esmaeil Seraj；Rohan Paleja；Luis Pimentel；Kin Man Lee；Zheyuan Wang；Daniel Martin；Matthew Sklar；John Zhang；Zahi Kakish；Matthew Gombolay

**论文：** [arXiv](https://arxiv.org/abs/2606.20962) · [PDF](https://arxiv.org/pdf/2606.20962)

**方法：** 类特定FCN/LSTM编码、HetGAT注意力消息、Gumbel二值化；每类PPO策略配共享集中Critic。

**实验协议：** PCP/FireCommander小中大网格；训练曲线3随机种子，100个共同初始条件测试，SE不能当100训练seed；噪声测16-bit消息。

**数据与任务：** Predator-Capture-Prey、FireCommander。

**指标：** 完成任务步数、迁移样本量、bit数、SNR/BER及测试SE。

**结果与负例：** PCP中型达到20步以下，从零约15M样本、迁移约3M；距离相关噪声即使高SNR仍明显损害表现。

**适用边界：** 迁移后继续训练，不是纯零样本；MAHAC复测未重现旧收敛水平，且只测两类网格任务，不能外推任意真实异质机器人。

**日期：** 2026-06（首次预印本年月）；首次预印本 2026-06-18

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10, 11, 12。

## [2026-06] ALEM

Benchmarking Open-Ended Multi-Agent Coordination in Language Agents

**作者：** Kale-ab Abebe Tessera; Andras Szecsenyi; Cameron Barker; Alexander Rutherford; Davide Paglieri; Aidan Scannell; Henry Gouk; Elliot J. Crowley; Tim Rocktäschel; Amos Storkey

**论文：** [Paper](https://neurips.cc/virtual/2026/poster/139589) · [PDF](https://arxiv.org/pdf/2606.08340) · [Code](https://github.com/alem-world/alem-env)

**方法：** JAX环境把空间地图与协作结构共同程序化，软专长允许跨角色行动，通过难度参数调节所需参与人数、交接窗口和非专长效率。提供符号、像素与文本接口，训练IPPO、MAPPO、HyperMARL-IPPO和PQN-VDN作参照，并对语言智能体的通信、记忆和推理作消融。

**实验协议：** 论文版本评价13个LLM的3主体同质团队，开放权重每难度20环境种子、闭源10种子，以95%分层bootstrap给区间。MARL主表预算为100000000与1000000000环境步，按预算选最佳算法；PPO系扫参每配置5种子，PQN为3种子。符号RL与文本LLM接口、训练预算和信息权限分别记录。

**数据与任务：** 九层程序生成世界，93项成就中含27项新增协作成就；同步硬/软任务、时限交接、协作建造与战斗，Easy/Medium/Hard控制执行难度。ALEM-LITE保留协作逻辑但仅有地表一层，用于扫参和吞吐比较。

**指标：** Base%、Coord.%和Total%分别按类别最大奖励217、159、376归一化，Total为奖励上限加权组合。另报告分任务成就、交易/复活、存活步数、解析率和计算成本；同地图种子用于配对比较。

**结果与条件：** Hard下13个LLM平均Total为6.2%；Gemini-3.1-Pro-High的Coord为17.5%，1000000000步MARL参照为17.6%，两者区间重叠。移除通信后该模型Coord为5.3%，移除记忆为13.1%；Gemma-4-31B对应8.8%、3.8%、8.6%。六个混合团队相对各自同质参照平均Base增加1.1点，Coord下降3.3点。

**适用范围：** 结果对应单一环境和论文的文本智能体接口；模型、提示、合法动作掩码与环境版本共同定义协议。人类参照为3位作者分别在Easy和Hard各玩1次，作为试点记录。当前源码版本环境0.2.2、语言栈v0.1.2与论文v2分别标注，在线榜单新增模型和分数另按其版本解释。

**日期：** 2026-06 (首次预印本2026-06-06；正式NeurIPS 2026评测与数据集轨道)；首次预印本 2026-06-06

**正文版本：** arXiv 2606.08340v2, 2026-11-24, 51 pages

**论文位置：** PDF 2, 3, 4, 5, 6, 7, 8, 9, 10, 21, 22, 23, 24, 26, 27, 28, 33, 49

## [2026-07] COMAD

Offline Multi-agent Continual Cooperation via Skill Partition and Reuse

**作者：** Yuchen Xiao；Lei Yuan；Ruiqi Xue；Tieyue Yin；Yang Yu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/xiao26v.html) · [PDF](https://arxiv.org/pdf/2606.25389)

**方法：** 全局VAE技能编码向局部历史先验蒸馏；任务头扩展/复用，NCE密度近似重用权重，技能引导优势加行为正则。

**实验协议：** 九任务流、5训练种子、每次32评估episode；task-bounded协议可用任务身份路由；曲线阴影为0.2×SD，不是CI。

**数据与任务：** LBF、Cooperative Navigation、SMAC、SMACv2、MA-MuJoCo。

**指标：** 最终平均性能、前向/后向迁移；归一回报与胜率分别按环境定义。

**结果与负例：** 整体64.34对OWL59.84；CN Medium47.05低于简单微调60.67；Stalker-Zealot Expert72.20低于OWL77.49，Dynamics Expert也未超过OWL。

**适用边界：** 状态熟悉度只是语义可复用性的代理；理论几何混合/约束分析不保证神经多头算法全局收敛，实际密度门控未求精确拉格朗日乘子；使用任务边界。

**日期：** 2026-07（会议年月；首次预印本及论文集上线另列）；首次预印本 2026-06-24；论文集上线 2026-09-29

**论文位置：** PDF 4, 5, 6, 7, 8, 9。

## [2026-07] AdvEvo-MARL

AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning

**作者：** Zhenyu Pan；Yiting Zhang；Zhuo Liu；Yolo Y. Tang；Zeliang Zhang；Haozheng Luo；Chenwei Xu；Yuwei Han；Jianshu Zhang；Dennis Wu；Hong-Yu Chen；Haoran Lu；Haoyang Fang；Manling Li；Chenliang Xu；Philip S. Yu；Han Liu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/pan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf)

**方法：** 约4000攻击改写样本先SFT warm-up；随后按角色组平均return构造public baseline，REINFORCE++裁剪/KL更新；防守者奖励兼顾局部响应、最终系统安全、任务和格式，训练中途调整安全/任务权重。

**实验协议：** 三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

**数据与任务：** 公开越狱种子与NetSafe评估集；数学训练样本、AIME、LiveCodeBench、GPQA

**指标：** 最终ASR、曾出现不安全响应的成员比例CR、任务Acc/Pass@1；不能互换

**结果与负例：** 完全图7B在UserHijack/GPQA ASR11.16%、CR28.64%；链NetSafe7B ASR.99%，RLbreaker .92%更低。完全图AutoInject/AIME CR45.23%，不能照抄正文所有CR低于35%的说法。

**适用边界：** 无形式安全或均衡收敛保证；组内baseline依赖同轨迹行为，不能自动宣称无偏。数学训练写从MATH-500取4000题，去重/重复采样口径未清，保留来源限制；小型指定拓扑和裁判下收益不代表一般部署安全。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] ACC-MARL

Automata-Conditioned Cooperative Multi-Agent Reinforcement Learning

**作者：** Beyazit Yalcinkaya；Marcell Vazquez-Chanlatte；Ameesh Shah；Hanna Krasowski；Sanjit A. Seshia

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/yalcinkaya26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yalcinkaya26a/yalcinkaya26a.pdf)

**方法：** 以最小化且随轨迹推进的DFA扩展状态，冻结预训练GATv2任务编码器，与共享IPPO策略及势函数奖励塑形结合；用学习的值枚举指派。

**实验协议：** TokenEnv全局状态以本体视角编码，同时观察所有当前DFA；2/4智能体，训练DFA≤5状态、OOD≤10；五种子、每设置1000评估episode。

**数据与任务：** TokenEnv Buttons/Rooms；Reach、ReachAvoid、RAD任务分布

**指标：** 团队任务全完成概率、OOD成功率、随机/枚举任务指派差异

**结果与负例：** Rooms四体RAD随机指派.795、枚举.830；OOD RAD .392对无预训练.281。Buttons两体Reach预训练.860低于未预训练.920。

**适用边界：** 全局可观测与全体任务结构条件不能当作局部部分可观测执行；理论依赖任务表示保真及相应折扣/终止条件，神经嵌入并非已证单射；枚举指派随团队阶乘增长，预训练也非处处获益。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 14。

## [2026-07] ICRL4AHT

Benchmarking the Limits of In-Context Reinforcement Learning for Ad-Hoc Teamwork

**作者：** Yuheng Jing；Kai Li；Jiajun Zhang；Zeyao Ma；Jiaxi Yang；Lei Zhang；Zhe Wu；Jinmin He；Junliang Xing；Jian Cheng

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/jing26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jing26d/jing26d.pdf)

**方法：** OvercookedV2学习历史数据，AD模仿学习进程、DPT用专家动作；训练只用RL伙伴，测试只用四类启发式伙伴。整段历史内伙伴固定，Transformer在线仅改上下文而不更新参数。

**实验协议：** 每layout原始约11.96亿transition、过滤约1.495亿、80伙伴；每伙伴实例100局，先算实例均值，再汇报五实例均值/SD；两个互斥测试分布。

**数据与任务：** OvercookedV2六训练布局、两未见布局、H1–H4伙伴；JSONL manifest与HDF5历史

**指标：** 原始回报、逐局适应曲线、末20减首20局gain、上下文/模型规模消融

**结果与负例：** test-wide/H1 AD−18.0、DPT−23.4对随机0；cramped-down平均AD .8/DPT .6对随机4.3。250→2000历史无一致改善；强H4自完成会抬高整体回报。

**适用边界：** 结论限于所测架构、训练分布和固定伙伴；没有直接检验模型中的Bayesian推断。增加伙伴动作后的−14.5高于−23.4，不能据此宣称所有上下文设计都退化。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 5, 6, 7, 8。

## [2026-07] PANDA

Bilevel Optimization over Saddle Points of Zero-Sum Markov Games

**作者：** Zihao Zheng；Irwin King；Songtao Lu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/zheng26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26d/zheng26d.pdf)

**方法：** 近似求双方BR构造Nikaido–Isoda gap，再优化惩罚内层和上层参数；仅用一阶PG，避免求下层均衡映射的二阶超梯度。

**实验协议：** 表格softmax、策略及初态有统一正下界，目标平滑且惩罚内层满足PL条件；实验3种子，比较相同环境样本或轨迹数。

**数据与任务：** 5状态/3×3动作合成激励设计；5×5与20×20 Sentinel-Intruder。

**指标：** 上层激励/禁区访问损失、下层NE gap、总样本数、平均平方梯度范数。

**结果与负例：** 外迭代约epsilon^-1、总采样约epsilon^-3；lambda1上层较好但NE gap大，lambda10更接近均衡却牺牲上层，不能只报一个奖励。

**适用边界：** 非凸不等于无条件；PL与正概率下界为实质假设；epsilon口径是平均平方梯度，不是全局最优或保证无禁区访问。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 5, 6, 7, 8, 9。

## [2026-07] BHEA / BHEA-AT

Budget-Efficient Attacks and Robustness Training for Cooperative MARL

**作者：** Junyong Jiang；Xin Yuan；Longhe Lin；Songze Li；Lu Dong

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/jiang26ba.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ba/jiang26ba.pdf)

**方法：** 预算B统计被攻击的时间步，容量K统计同一步可劫持成员数；selector含no-op与不放回成员选择，action attacker替换动作；PPO交替更新，攻击器快照按时间rank采样。

**实验协议：** SMAC六地图、匹配B/K攻击预算；主表均值/SD；正文所读位置未明确独立训练种子数，不将误差条假设成五种子。只需联合观测，不需受害策略梯度/Q。

**数据与任务：** SMAC；另MPE与MAPPO/MADDPG扩展

**指标：** 正常/随机/EGA/Wolfpack/BHEA下胜率、B/K敏感性、训练小时

**结果与负例：** MMM的BHEA攻击下BHEA-AT99.2±.8%，Vanilla8.1±3.2%；该图训练18h对Vanilla9h、ROMANCE30h、WALL47h，效率是相对稳健训练基线而非零成本。

**适用边界：** B不是被替换动作总数，K与B共同决定强度；公开仓库默认SC2.4.10、原SMAC常用4.6，环境版本须固定。历史时间新不必然更强，预算内已测攻击稳健不等任意对手安全。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] SELF-REDTEAM

Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models

**作者：** Mickel Liu；Liwei Jiang；Yancheng Liang；Simon Shaolei Du；Yejin Choi；Tim Althoff；Natasha Jaques

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/liu26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf)

**方法：** 私有推理仅公开答案；有害/良性种子各半，分类器给零和结果奖励，另加格式与改写忠实度奖励；角色内归一Re++，可混自蒸馏SFT。

**实验协议：** 26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

**数据与任务：** WildGuardTest、WildJailbreak、HarmBench、OR-Bench、XSTest、StrongREJECT、DAN、AlpacaEval2；PAIR/AutoDAN/X-Teaming动态评估

**指标：** 攻击成功率↓、适当拒绝率↑、良性服从率↑、长度控制指令胜率、攻击多样性

**结果与负例：** Qwen14B HarmBench ASR .217→.106、AlpacaEval36.91→38.09；Llama8B AlpacaEval24.74→21.41，安全改善并非零能力成本。

**适用边界：** 理论安全依赖精确均衡、任意提示可偏离和拒绝得零的特定奖励模型，至多是模型奖励期望结论；实际加入额外塑形且共享参数，不等独立策略最小最大求解，不能宣称每次生成绝对安全。分类器可能错判，SFT保能力也会削弱部分安全指标。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] CooT

CooT: Learning to Coordinate In-Context with Coordination Transformers

**作者：** Huai-Chih Wang；Hsiang-Chun Chuang；Hsi-Chun Cheng；Dai-Jie Wu；Shao-Hua Sun

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/wang26ag.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ag/wang26ag.pdf)

**方法：** 隐藏效用产生偏好伙伴，MAPPO训练伙伴/最佳响应配对；GPT-2监督学习BR轨迹，查询状态接在多回合上下文后预测动作，测试滚动替换旧轨迹。

**实验协议：** 36个HSP偏好伙伴/BR的轨迹，5回合窗口；3训练种子，每种子50回合后先取种子均值再算SD；GRF测试10个未见伙伴对。

**数据与任务：** Overcooked五布局；GRF 3-vs-1 with keeper。

**指标：** 回报、BR-proximity、每200步进球数、跨回合适应。

**结果与负例：** Overcooked整体68.79±2.33对HSP56.16±2.38，但Coord.Ring38.30低于HSP41.10；GRF进球2.50±.59对HSP1.46±.31，进球数不是成功率。

**适用边界：** 最终transformer是监督学习的策略蒸馏，RL用于生成伙伴与响应数据；BR是训练得到的近似响应，不能当全局最优或任意伙伴充分覆盖。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 7。

## [2026-07] DECOR

DECOR: Learning to Decompose and Collaborate in Deep Search via Multi-Agent Reinforcement Learning

**作者：** Ruiqing Chen；Zekun Zhang；Gong-Duo Zhang；Lihong Gu；Lin Zhou

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/chen26gp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gp/chen26gp.pdf)

**方法：** Planner与Answerer只读过滤记忆，Filter读原始检索；角色内组归一和序列级裁剪，4K记忆触发冻结摘要器；F1/语义结果奖励加角色裁判。

**实验协议：** Qwen3-8B-Instruct，Wikipedia2018/E5、最多四轮每轮五文档；混合五训练集、七测试集，评估DeepSeekV3.1裁判，推理温度0。

**数据与任务：** NQ、TriviaQA、HotpotQA、2WikiMQA、MuSiQue、Bamboogle、PopQA

**指标：** 词级F1、LLM裁判正确率、奖励权重/噪声敏感性

**结果与负例：** HotpotQA F1 58.3对Search-R1 55.8；MuSiQue F1 23.8低于SimpleDeepSearcher24.9；2WikiMQA61.2低于R1-Searcher61.8。

**适用边界：** 角色裁判奖励是启发式信用代理而非因果贡献证明；语义裁判与训练反馈存在评价依赖。隔离检索噪声不等证据已验证，摘要器成本及过滤遗漏应单列；未报告跨训练种子的置信区间。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] Way-SE / Way-SE-2S

Decentralized Bandits without Global Clock for Dynamic Matching Market

**作者：** Mengtong Gao；Zhenhe Zhang；Jichen Li；Wentao Zhou；Xuanzhi Xia；Jing Chen

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/gao26ak.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gao26ak/gao26ak.pdf)

**方法：** 本地循环指针、等待K轮后淘汰被更优参与者占用的arm；双边版以递减Restless Ping找已释放匹配，效用UCB/LCB驱动探索与利用。

**实验协议：** 一侧学习仅到达不离开；双侧允许进出但理论使用最终稳定时刻；主要15 arms、T20万/25万、gap.01；另模拟100/200 arms。

**数据与任务：** 合成动态双边匹配市场，POSM为玩家最优稳定匹配基准。

**指标：** 个体累计/瞬时regret、人口事件后的恢复、gap与规模敏感性。

**结果与负例：** 一侧界K²logT/gap²；双侧含T^(1−1/K)项，K大时接近线性；静态对照可能初期快，但人口变化后陷入次优匹配。

**适用边界：** 这是去中心化matching bandit，不是一般Dec-POMDP神经控制；拒绝/成功反馈需可辨，偏好漂移与永不稳定的人口变化没有同一界，不能声称任意持续非平稳下对数regret。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 4, 5, 8, 9。

## [2026-07] D²TR

Decentralized and Disentangled Task–Role Representation Learning for Generalizable Offline Multi-Agent Meta Reinforcement Learning

**作者：** Lei Yuan；Ruiqi Xue；Yang Yu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/yuan26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yuan26m/yuan26m.pdf)

**方法：** 全局/局部任务编码用InfoNCE与转移奖励重建，stop-gradient全局表示蒸馏；LLM生成子目标标签代码或聚类行为描述以形成角色标签，角色对比学习；OMIGA加权BC约束行为支持。

**实验协议：** 离线训练无新环境交互；部署可给局部上下文或另收最多十条轨迹。主表三训练种子；在线适应每seed20run不等60独立训练。SMACv2五训练任务、十二测试任务。

**数据与任务：** CN Target/Agent、SMAC Marine Easy/Hard/Stalker–Zealot、SMACv2三种族

**指标：** IID/OOD任务胜率、上下文条数适应曲线、角色标签/蒸馏消融

**结果与负例：** 八环境平均OOD .56对Backbone .51；CN Target .39对.28；Marine Hard .66低于HiSSD .72，Terran .23低于HiSSD .26，不能照抄所有环境均最优。

**适用边界：** 角色标签和LLM语义/聚类质量是额外先验与成本；对比/重建是互信息代理而非无误差辨识或独立性证书。部署主动收轨迹有交互预算；离线训练与零交互部署分开，行为支持不足仍受限。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-07] Competitive Newsvendor PPO

Deep Reinforcement Learning Finds Bayes-Nash Equilibrium in Competitive Newsvendor Problems

**作者：** Kassian Köck；Fabian Raoul Pieroth；Martin Bichler

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/kock26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kock26a/kock26a.pdf)

**方法：** 两报童连续库存选择与需求转移；分析完备/私有成本Bayes博弈的单调VI结构，独立PPO自博弈后以Monte Carlo和网格最佳响应验证均衡差距。

**实验协议：** 10随机种子；主要定理限两主体、完美替代、U[0,1]需求及规范库存；训练每迭代20k步，完备信息100迭代、Bayes400。

**数据与任务：** 合成竞争库存：对称/非对称成本、离散私有成本类型、均匀及Gaussian需求对照。

**指标：** 策略与解析NE/估计BR距离、最大单方偏离收益、跨种子动作偏差。

**结果与负例：** 对称成本.5时库存约.5858；非对称约(.8046,.2191)；报告完备信息相对BR误差<.4%、Bayes<1%，并非只看奖励稳定。

**适用边界：** VI方法在单调条件下有理论保证，PPO仅经验检验；一般需求、n主体替代规则与神经策略收敛未被该定理覆盖，BR本身为数值估计。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 6, 7, 8。

## [2026-07] OMAD

Diffusing to Coordinate: Efficient Online Multi-Agent Diffusion Policies

**作者：** Zhuoran Li；Hai Zhong；Xun Wang；Qingxin Xia；Lihua Zhang；Longbo Huang

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/li26jv.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jv/li26jv.pdf)

**方法：** 分解各主体扩散路径，以变分熵下界替代不可算熵；中央分布价值函数给联合动作信号，同步优化各策略并自动调温，目标网络收集真实交互。

**实验协议：** MPE与MAMuJoCo共10任务，5种子，每次10回合，阴影1SD；Ant消融比较2/4/8/12/16去噪步。

**数据与任务：** MPE合作导航/物理欺骗；HalfCheetah、Ant、Walker2d、Swimmer。

**指标：** 平均episode return、达到对照峰值的交互步、覆盖网格、训练与批量评估耗时。

**结果与负例：** Ant 250k步覆盖934格，对HATD3 662/HASAC753；8步约6000回报，2/4步不足4500；8→16步训练22→26小时，额外计算不免费。

**适用边界：** 熵ELBO是代理而非精确联合熵；给定共享状态的因子化不等于任意关联动作分布；性能依赖温度和价值支持上界，样本效率与部署时延分开。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 4, 6, 7, 8。

## [2026-07] Average-Reward Robust MGs

Distributionally Robust Markov Games with Average Reward

**作者：** Zachary Andrew Roch；Yue Wang

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/roch26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/roch26b/roch26b.pdf)

**方法：** 用诱导鲁棒MDP的Bellman最优响应建立集合映射；Nash迭代需均衡oracle与额外选择条件；两时间尺度Robust TD Descent优化Moreau平滑TD gap。

**实验协议：** 有限鲁棒博弈；不可约要求任意确定联合策略和不确定核诱导链不可约，不确定集紧凸；弱通信另有专门条件；TD步长满足Robbins–Monro。

**数据与任务：** 分布鲁棒平均回报Markov game理论；无深度MARL胜率实验。

**指标：** 鲁棒NE、Bellman/TD gap、平滑目标驻点与折扣到平均回报近似。

**结果与负例：** 给一般多链情形可能无平稳NE的反例；Nash迭代在附加假设下到NE，TD方案仅弱收敛到平滑目标驻点，二者结论不能互换。

**适用边界：** 驻点未必NE，找到全局零gap才有均衡含义；省去NE oracle不消除联合动作维数增长，亦不覆盖未知环境深网无模型学习。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 4, 7, 8。

## [2026-07] HPS

HPS: Hyperspherical Parameter Sharing for Efficient Multi-Agent Reinforcement Learning

**作者：** Hu Fu；Pengyi Li；Hao Chen；Xuanyu Xiang；Biao Luo；Yihua Tan

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/fu26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fu26k/fu26k.pdf)

**方法：** 共享层权重L2归一到单位球面，归一化Jacobian过滤径向梯度；用本地观测与agent-ID的FiLM生成器恢复缩放/平移。与独立网络、全共享及子网/角色共享比较。

**实验协议：** QMIX主比较，VDN/QPLEX扩展；冲突诊断三种子，主实验四独立训练run，图为中位数和25–75百分位，非95%CI。

**数据与任务：** SMACv1/v2、VMAS、Predator-Prey stag-hunt三规模

**指标：** 中位胜率、团队回报、径向/切向冲突密度、参数使用量

**结果与负例：** stag-hunt中型117.41±.41对FuPS114.58±1.57，小型69.77低于FuPS70.08。去任一模块退化，简单Zerg任务全共享仍强。

**适用边界：** 单位权重归一过滤径向梯度是局部几何事实，不保证全局消除所有成员冲突；切向仍可冲突，缩放生成器仍由团队目标训练。多数实验每体有ID，不能直接推广未见成员身份。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 18。

## [2026-07] HiMAP-Travel

HiMAP-Travel: Hierarchical Multi-Agent Planning for Long-Horizon Constrained Travel

**作者：** The Viet Bui；Wenjun Li；Yong Liu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/bui26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bui26b/bui26b.pdf)

**方法：** Coordinator分配日期资源，Executor并行执行；类型化拒绝触发重规划，监视器原子check/commit与回滚；按角色分组GRPO及FIFO更新共享模型。

**实验协议：** Qwen3-4B/8B；45训练、180验证、1000测试；100epoch、组4、8192上下文、最多3轮议价/每天15工具调用；受控DeepTravel匹配模型、训练、工具及总调用预算，4种子。

**数据与任务：** TravelPlanner、FlexTravelBench。

**指标：** Final Pass Rate、细项约束满足、交付率、延迟与训练种子标准差。

**结果与负例：** 8B测试FPR52.65%对受控DeepTravel43.98%，验证52.78%；Room Rule由4B的37.92降至8B32.73%；较ATLAS/MTP比较含骨干与架构差异。

**适用边界：** 事务保证限预算/去重/模式锁等监视器跟踪字段，不保证路线、时间和常识；45训练查询的覆盖有限，角色共享及异步更新也不等于独立策略同步联合PG。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 5, 6, 7。

## [2026-07] HyPOLE

HyPOLE: Hyperproperty-Guided Multi-Agent Reinforcement Learning under Partial Observation

**作者：** Arshia Rafieioskouei；Tzu-Han Hsu；Matthew Lucas；Borzoo Bonakdarpour

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/rafieioskouei26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/rafieioskouei26a/rafieioskouei26a.pdf)

**方法：** 有限trace HyperLTL，Skolem函数实现存在量词对前置全称trace的依赖；训练全局轨迹并用encoder-decoder预测局部不可见路径，VDN/QMIX/QTRAN学习策略。

**实验协议：** 九SMAC、五MessySMAC、四WildFire；曲线中位数和25–75百分位；SMAC baseline使用原有shaped reward。MessySMAC随机初态K和观测噪声ϕ分别指定。

**数据与任务：** SMAC、MessySMAC、部分观测WildFire，focus-fire/kite/medivac/corridor等人工规范

**指标：** 中位胜率、学习步数、规范鲁棒度与满足概率；定性战术

**结果与负例：** corridor+QMIX约60%对普通QMIX低于5%；部分MessySMAC变体到约25%而baseline零。收益取决于规范，本文也研究不能有效指导的公式。

**适用边界：** 这是规范指导的学习，不是部署shield或对全部未知轨迹的安全证书。理论须path-consistent映射、可实现Skolem见证及学到满足IGM的最优Q；预测路径误差和有限训练不受该条件保证。鲁棒度优化与实际满足率分开报告。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 18。

## [2026-07] LMAC

LLM-Guided Communication for Cooperative Multi-Agent Reinforcement Learning

**作者：** Sangjun Bae；Yisak Park；Sanghyeon Lee；Seungyul Han

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/bae26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bae26c/bae26c.pdf)

**方法：** GPT4.1按观测维度说明产生初始协议，依次增强重建和降低智能体间知识差；QMIX配消息编码/状态解码及循环一致性，LLM不参与在线执行。

**实验协议：** 每任务5000条QMIX轨迹用于协议设计，最多两次修订；五种子均值/SD，最佳阈值α；CTDE训练可见全局状态，执行经预生成通信协议。

**数据与任务：** SMAC-Comm、LBF、GRF、SMACv2

**指标：** 测试胜率、状态维度阈值重建成功、重建误差与跨体差异、通信/设计预算

**结果与负例：** SMACv2 3M步Terran67.87±2.77对QMIX61.69±5.4，Zerg42.18±4.37对34.79±4.7。

**适用边界：** 状态重建和循环一致性不保证任务充分信息或安全；协议设计需环境语义与离线轨迹，成本另计。QMIX+State是该骨干全状态参照而非理论性能上界；不能将无在线LLM调用误称无通信或无需设计成本。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] DMAWM

Learning Disentangled Multi-Agent World Model for Decentralized Control

**作者：** Di Xue；Jing Jiang；Shaowei Zhang；Wenhao Guo；Lei Yuan；Zongzhang Zhang；Yang Yu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/xue26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xue26e/xue26e.pdf)

**方法：** 局部递归后验仅依赖自身历史，中央交互预测器学习联合先验，双向stop-gradient KL对齐；真实与想象critic训练，PPO actor用4步潜空间rollout。

**实验协议：** 各基准400k真实步，5独立run均值±SD；5000步预热、每32步训练、16×64序列；想象1024并行，图像44×44；墙钟另3run/RTX3090。

**数据与任务：** SMAC、SMACv2、Melting Pot。

**指标：** 胜率、团队episode return、真实步数与墙钟时间。

**结果与负例：** SMAC 2c_vs_64zg胜率86.5±4.7对MAPPO19.8±7.7；2s_vs_1sc为98.3±1.4，低于MAPPO/MAT100；模型法真实步少不等于计算无开销。

**适用边界：** KL对齐是学习约束，未证明潜变量因果独立或任意新伙伴泛化；共享参数、吸收空主体和图像缩采样限定部署范围；400k对4M对照须明确。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 6, 7。

## [2026-07] MARTA

Learning Robust Multi-Agent Policies via Selective Adversarial Fault Induction

**作者：** David Henry Mguni；Yaqi Sun；Haojun Chen；Wanrong Yang；Amir Darabi；Larry Olanrewaju Orimoloye；Yaodong Yang

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/mguni26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mguni26a/mguni26a.pdf)

**方法：** Switcher看联合行为后选不故障或一个主体，Adversary覆盖该主体动作；故障成本或预算限制干预；QMIX/VDN主体与对抗策略结合SAC Switcher。

**实验协议：** 3训练种子、95%CI；每10k步评估超过100回合并报告最佳平均回报checkpoint；区分训练学得故障与测试外生触发、分布/概率/强度变化。

**数据与任务：** Traffic Junction、LBF、MPE SimpleTag、SMACv2。

**指标：** 团队回报、episode级碰撞率、故障概率与主体数敏感性。

**结果与负例：** 报告MARTA-QMIX相对QMIX在TJ/LBF回报增11.1%/44.6%；去掉学习式切换改随机触发退化；采用最佳检查点，不能当训练终点成绩。

**适用边界：** 理论是理想化DP/表格或线性条件，不直接覆盖QMIX深网与多组件并行学习；测试随机故障与训练对抗故障明确分开，经验容错不保证任意新攻击安全。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 6。

## [2026-07] MARCH

MARCH: Multi-Agent Reinforced Check for Hallucination

**作者：** Zhuo Li；Yupeng Zhang；Pengyu Cheng；Jiajun Song；Mengyu Zhou；Hao Li；Shujie Hu；Yu Qin；Erchao Zhao；Xiaoxi Jiang；Guanjun Jiang

**论文：** [ACL 2026](https://aclanthology.org/2026.acl-long.1828/) · [PDF](https://aclanthology.org/2026.acl-long.1828.pdf)

**方法：** Solver答题、Proposer拆QA、Checker不看原回答；多次核查投票后按所有答案一致给0否则−1；共享模型PPO分别估计Solver/Checker优势，Proposer不在所列梯度式中。

**实验协议：** Llama3.1-8B；BioASQ4721、2Wiki4500、MuSiQue4500问答上下文，无GT答案作训练奖励；评估Qwen3-235B判官，每query8次生成后投票。

**数据与任务：** RAGTruth、FaithBench、FACTS Grounding、ContextualJudgeBench；多跳QA各前500开发样本。

**指标：** 响应一致率、factuality、judge准确率、多跳QA正确率。

**结果与负例：** RAGTruth/FaithBench均分55.20→75.23(General)；FACTS STEM85.23而General80.12，跨域训练并非全面更好。

**适用边界：** 自检一致性是事实性代理，模型共同犯错或问题漏拆仍可能通过；盲检问题本身也可能携带假设；8次投票和文献引用baseline不等于同预算单次复现。

**日期：** 2026-07（会议年月）；论文集上线 2026-07

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] MARS-SQL

MARS-SQL: A Multi-Agent Reinforcement Learning Framework For Text-To-SQL

**作者：** Haolin Yang；Jipeng Zhang；Zhitao He；Alexander Zhou；Yi R. Fung

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/yang26dh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dh/yang26dh.pdf)

**方法：** Grounder和Generator分别GRPO，Validator在模型生成轨迹上SFT；执行反馈驱动多轮SQL修订，验证器重排候选。

**实验协议：** 3个7B模型，推理约21B；BIRD训练，BIRD-dev域内，Spider/Spider-DK域外；8条候选、最多8轮是性能配置。

**数据与任务：** BIRD、Spider、Spider-DK。

**指标：** Execution Accuracy；候选/交互轮数、延迟和显存需同时比较。

**结果与负例：** EX分别77.84/89.75/78.13%；Spider-DK低于Arctic-Text2SQL-R1的81.5%；去验证器BIRD降至68.71，收益不能全归于交互RL。

**适用边界：** 角色分阶段学习，不是联合团队策略梯度；8候选与3模型成本不能拿单次7B生成直接等预算比较。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] MARS²

MARS2: Scaling Multi-Agent Tree Search via Reinforcement Learning for Code Generation

**作者：** Pengfei Li；Shijie Wang；Fangyuan Li；Yikun Fu；Kaifeng Liu；Kaiyan Zhang；Dazhi Zhang；Yuqiang Li；Biqing Qi；Bowen Zhou

**论文：** [ACL 2026](https://aclanthology.org/2026.acl-long.1538/) · [PDF](https://aclanthology.org/2026.acl-long.1538.pdf)

**方法：** 两层Thompson采样选择主体/节点，横向生成或纵向改写；各策略对其生成节点做GRPO；树内相对优势与父/兄弟混合基线奖励塑形分别消融。

**实验协议：** 7992过滤后DeepCoder prompts，8B/14B Qwen3/AReaL；各主体匹配样本和优化步；部署统一60节点MCTS，公共测试引导、私有测试评价。

**数据与任务：** LiveCodeBench v6，2025-01至05题目。

**指标：** 单次pass@1、60节点搜索选解pass@1(MCTS)、pass@N。

**结果与负例：** Qwen3-8B单次58.3对GRPO52.5；AReaL-8B54.9低于单策略树训练55.4；AReaL-14B pass@N80.2也低于单策略81.1。

**适用边界：** 多主体样本预算需按全系统汇总；节点非独立样本，塑形不证明原目标策略不变；基准日期早于评测不自动排除所有模型污染，搜索能力与单模型能力分开。

**日期：** 2026-07（会议年月）；论文集上线 2026-07

**论文位置：** PDF 3, 4, 5, 6。

## [2026-07] MEAL

MEAL: A Benchmark for Continual Multi-Agent Reinforcement Learning

**作者：** Tristan Tomilin；Luka Van Den Boogaard；Samuel Garcin；Constantin Ruhdorfer；Bram Grooten；Fabrice Kusters；Yali Du；Andreas Bulling；Mykola Pechenizkiy；Meng Fang

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/tomilin26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tomilin26a/tomilin26a.pdf)

**方法：** JAX程序生成可完成烹饪的Overcooked布局，三档网格/墙密度；采用连续任务、重复任务和冻结伙伴序列，支持不同团队规模。

**实验协议：** 主表20任务、每任务1亿环境步，五种子95%CI、任务身份已知且多输出头；另10/100任务和1–5团队规模；IPPO为主，另MAPPO/HAPPO。

**数据与任务：** Overcooked；另有JAXNAV/SMAX/MPE扩展

**指标：** 单体烹饪周期归一汤量S、加权遗忘F、相对单任务学习AUC的FT、休眠神经元

**结果与负例：** 100任务EWC S0.23±.03，OnlineEWC1.45±.05；主表PackNet保留最好但FT仍负。Level2两体S1.34、三体1.43、四体.86。

**适用边界：** 不是新通用最优算法；任务ID/独立输出头条件不可忽略。归一S可大于1；FT分母1−基线AUC须注意范围，遗忘和迁移不等角色稳定，更多成员非单调改善。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-07] Epoch Optimistic MLE for POMGs

Minimax-Optimal Policy Regret in Partially Observable Markov Games

**作者：** Raman Arora

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/arora26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/arora26b/arora26b.pdf)

**方法：** 世界通道/对手聚合分解，累计似然置信集选乐观策略；几何epoch内保持策略，统计失配提前终止；每次换策略预热m−1回合，使有限记忆对手稳定。

**实验协议：** 理论：真实模型在候选类、正概率/有界对数似然、κ步弱揭示、KL到通道误差转换、有限记忆且反应时不变；乐观规划与MLE作为可求解子问题。

**数据与任务：** 有限/线性/低秩POMG模型族；本条记录理论协议，不与SMAC排行榜混比。

**指标：** policy regret、aggregate Eluder维数、切换数、记忆长度与时域依赖。

**结果与负例：** 在列明条件下给T与维数的根号阶上界及匹配量级下界；统计提前终止用于防止无信息策略长期占据一个epoch。

**适用边界：** 根号T不是对任意自适应对手的保证；一般函数参数化不自动满足坐标结构和KL可识别性，平滑会改变概率下界常数，计算oracle成本未由样本界解决。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 4, 5, 6, 7。

## [2026-07] Mixture-of-Minds

Mixture-of-Minds: Multi-Agent Reinforcement Learning for Table Understanding

**作者：** Yuhang Zhou；Mingrui Zhang；Ke Li；Mingyi Wang；Qiao Liu；Qifei Wang；Jiayi Liu；Fei Liu；Serena Li；Weiwei LI；Mingze Gao；Abhishek Kumar；Xiangjun Fan；Zhuokai Zhao；Lizhu Zhang

**论文：** [ACL 2026](https://aclanthology.org/2026.acl-long.112/) · [PDF](https://aclanthology.org/2026.acl-long.112.pdf)

**方法：** MCTS式分支产生最终答对的伪金计划/代码，再逐角色GRPO；计划以格式/BLEU、代码以执行/操作F1/输出相似度、回答以精确匹配训练。

**实验协议：** TableInstruct4897训练问答，TableBench836测试和FinQA1147；逐步冻结已训练上游；单次温度0、扩展搜索温度1，分支数按角色不同。

**数据与任务：** TableBench事实核查/数值推理/数据分析；FinQA域外表格。

**指标：** 分类任务准确率、总体分数、单次与test-time scaling结果。

**结果与负例：** Qwen3-8B总体57.44，对直接GRPO53.69；额外搜索后60.35；数值推理74.75仍低于GRPO78.34，不能称所有子任务均领先。

**适用边界：** 是角色分阶段优化，非完整轨迹同时联合PG；最终答对只筛出伪标签，不保证中间计划因果正确；BLEU/结构相似为代理奖励，额外搜索有额外成本。

**日期：** 2026-07（会议年月）；论文集上线 2026-07

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] Submodular MARL

Multi-Agent Reinforcement Learning with Submodular Reward

**作者：** Wenjing Chen；Chengyuan Qian；Shuo Xing；Yi Zhou；Victoria G. Crawford

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/chen26dk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26dk/chen26dk.pdf)

**方法：** 已知动力学用边际团队奖励构造局部MDP并依次选策略；未知动力学UCBGVI同时估计转移与边际奖励。

**实验协议：** 有限时域表格环境、独立局部转移、可查询任意子集的单调次模奖励oracle；主文为理论分析，无主实验结果。

**数据与任务：** 理论模型：独立转移合作Markov系统

**指标：** 1/2近似值、误差项、1/2-regret、局部状态动作样本复杂度

**结果与负例：** 已知转移的值下界为最优值的一半减εKH；未知转移给出相对1/2最优参照的次线性regret项。

**适用边界：** 不是一般Dec-POMDP最优性或标准regret保证；独立转移与子集奖励可查询是关键假设。正文定理与前文简写的复杂度表述须以定理为准；无深度神经环境经验验证。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-07] Linear MAIL / DQN-Explore-BC

Multi-agent imitation learning with function approximation: linear Markov games and beyond

**作者：** Luca Viano；Till Freihaut；Emanuele Nevali；Volkan Cevher；Matthieu Geist；Giorgia Ramponi

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/viano26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/viano26a/viano26a.pdf)

**方法：** 独立线性Markov game中分析soft-linear专家策略的BC；交互阶段固定一方专家、另一方LSVI-UCB-ZERO探索，再互换并BC；深度版以DQN末层特征重估探索bonus。

**实验协议：** 理论依赖线性结构、可实现专家及特征集中系数；交互可在访问状态查询专家；3×3零和Gridworld比较288/80/262维表示，再用已解棋类solver供查询。

**数据与任务：** Gridworld、Tic-Tac-Toe、Connect4。

**指标：** Nash gap、专家查询次数/数据量、对不同强度对手胜率。

**结果与负例：** Connect4对近似BR胜率.21±.04对BC0；Tic-Tac-Toe交互版缩小Nash gap，而BC可能拟合训练集仍不能恢复均衡。

**适用边界：** 交互专家oracle比固定数据更强；Connect4仅对指定对手胜率，未计算精确可利用性；深度特征会随数据更新，不能直接继承固定线性理论。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 6, 7, 8。

## [2026-07] OMSD

Offline Multi-Agent Reinforcement Learning via Sequential Score Decomposition

**作者：** Dan Qiao；Wenhao Li；Shanchao Yang；Hongyuan Zha；Baoxiang Wang

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/qiao26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiao26d/qiao26d.pdf)

**方法：** 联合IQL价值引导，逐智能体条件扩散估计低噪score；按更新后的动作前缀顺序优化确定性DiLac策略，部署无需扩散迭代或顺序动作。

**实验协议：** MPE和OMAR/OG-MARL/OMIGA MaMuJoCo数据，五种子；大部分基线引用原论文，MADiff标准误转换为五种子标准差。

**数据与任务：** 双模态bandit、MPE三任务、MaMuJoCo2–6体

**指标：** MPE随机/专家基准归一分、MaMuJoCo原始回报、训练顺序/正则消融

**结果与负例：** MPE平均126.7±11.4，但CoopNavigation Expert102.3低于DoF126.3；OMIGA2Ant MediumReplay1009低于OMIGA1105。

**适用边界：** 精确链式分解不等有限扩散估计无误差；局部更新冻结suffix项，所用条件score是协调代理，不是完整联合KL对动作的全导数。双模式TV例子不推出任意相关数据均指数失配；数据源、原始/归一回报与基线预算分开。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-07] ROSE / SOS-MD

Offline Two-Player Zero-Sum Markov Games with KL Regularization

**作者：** Claire Chen；Yuheng Zhang；Xinyu Liu；Zixuan Xie；Shuze Daniel Liu；Nan Jiang

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/chen26gk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gk/chen26gk.pdf)

**方法：** ROSE逐时域回归Q并解正则鞍点；SOS-MD以两方镜像下降近似该鞍点，使用最后迭代策略回传价值。

**实验协议：** 有限时域、有限动作、参考支持内策略、独立采集轨迹、函数类Bellman完备；单边偏离覆盖、最小正参考概率及耦合η/H条件。

**数据与任务：** 理论两人零和Markov博弈，无主文经验数据集

**指标：** 参考支持内正则对偶间隙、样本数n、每阶段自博弈迭代T、覆盖系数

**结果与负例：** 在所列条件下统计项为软O(1/n)，近似求解有软O(1/√T)与1/T残差；不含未正则原博弈的近似偏差。

**适用边界：** 不是无需覆盖或任意KL强度的离线保证；只能比较参考策略支持内的偏离。精确鞍点不等廉价神经求解；不以该理论速率替代连续控制实证。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-07] Risk-Averse AC

Provably Convergent Actor-Critic for MARL through Risk-aversion

**作者：** Yizhou Zhang；Eric Mazumdar

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/zhang26ei.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26ei/zhang26ei.pdf)

**方法：** 两玩家一般和Markov博弈加入各自虚拟对手，以惩罚对手分布偏离真实策略；构成四玩家stage game，预条件梯度及RQE Bellman耦合更新。给出加权强单调和Bellman收缩条件。

**实验协议：** 有限状态/动作、奖励[0,1]、均匀遍历与探索下界、光滑正则及足够小折扣等条件；理论表格算法，神经网络实验是额外经验扩展。gridworld十run，MPE五run。

**数据与任务：** Inspection Game、合作/背叛gridworld、MPE Simple Tag固定一个good agent

**指标：** 到RQE的策略平方误差、收敛率、MA100回报、跨run方差

**结果与负例：** MPE五run最终36.74±2.65，对MAPPO35.50±4.91、MADDPG30.20±9.53；部分经验配置不满足单调条件，不能用它们验证定理全部假设。

**适用边界：** 收敛到风险调整RQE，非原风险中性Nash或任意多成员均衡。采样常步长界有O(α)残差；确定性耦合迭代线性收敛与采样actor-critic不混。快actor/慢critic与常见设置相反，依赖收缩和充分探索。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-07] RSPG / MFAX

Recurrent Structural Policy Gradient for Partially Observable Mean Field Games

**作者：** Clarisse Wibault；Johannes Forkel；Sebastian Rene Towers；Tiphaine Wibault；Juan Agustin Duque；George Whittle；Andreas Schaab；Yucheng Yang；Chiyuan Wang；Michael A Osborne；Benjamin Moll；Jakob Nicolaus Foerster

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/wibault26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wibault26a/wibault26a.pdf)

**方法：** 解析求个体转移和均值场更新，只采公共噪声；GRU编码公共观察历史并对所有个体状态广播；梯度穿过个体转移/奖励，不穿过均值场。

**实验协议：** 需已知动力学、公共部分信息充分性；连续动作离散网格；NVIDIA L40S、10种子95%CI，用墙钟而非不等价的环境步比较。

**数据与任务：** MFAX的Linear Quadratic、Beach Bar、Macroeconomics。

**指标：** 完美信息响应类下近似exploitability、墙钟时间、均值场分布和历史依赖。

**结果与负例：** RSPG在三环境最低或次低exploitability；Macroeconomics中无记忆SPG接近，因为当前观察已含较充分聚合信息。

**适用边界：** 公共历史充分性并非普遍成立；评估响应类比可部署策略更强，是保守regret样上界，不是精确均衡距离；不属于未知动力学纯model-free算法。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 5, 6, 8。

## [2026-07] GTR

Role-Level Inductive Bias for Cross-Task Generalization in Multi-Agent Reinforcement Learning

**作者：** Chang Yao；Youfang Lin；Shoucheng Song；Hao Wu；Shengkun Yang；Yuqing Ma；Kai Lv

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/yao26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yao26i/yao26i.pdf)

**方法：** 局部实体集合cross-attention、GMM角色后验及KL；置信度加权DPP鼓励差异；抽象动作意图、角色转移和团队奖励预测约束表示，角色进入感知/RNN和可变规模mixer。

**实验协议：** 四随机种子均值/SD；SMAC源任务训练、目标任务zero-shot，few-shot另需继续训练；同任务和SMACv2另测。

**数据与任务：** SMAC/SMACv2源–目标单位数/组成改变

**指标：** 胜率、迁移训练曲线、角色/意图/影响模块消融

**结果与负例：** 8m_vs_9m目标.91±.04对RPG .56±.21；4s5z_vs_4s7z .47±.09对.18±.25；更难10m_vs_12m仍仅.10±.02，非已解决任意规模。

**适用边界：** 后验最大概率用作utility是置信代理，不是真实任务贡献；归一logdet和attention结构不保证所有人数分布不变。角色/奖励预测与因果影响不同；源任务、零样本与再训练收益不可合并。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-07] Salus

Salus: Strategic Diagnostic Testing for Complex Diagnosis via Multi-Agent Reinforcement Learning

**作者：** Shuohao Gao；Xuanzhong Chen；Lingxiao Luo；Zilin Ding；Rong Han；Rui Jiang；Ting Chen

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/gao26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gao26c/gao26c.pdf)

**方法：** DR提出鉴别诊断、SC决定停止、WP请求检查；SFT后只对DR/SC做GRPO，每个固定临床状态采样新回答，不做完整轨迹联合RL。

**实验协议：** Qwen2.5-7B；8645训练病例，269复杂/483常规测试病例；组大小8，最多8轮，诊断候选5；主要指标给病例层95%CI。

**数据与任务：** CompDiag-Bench；LLM模拟检查环境，未记录检查由模型合成。

**指标：** Top-1/3诊断准确率、Oracle信息充分性、检查轮数及项目数。

**结果与负例：** 复杂病例Top-1 83.64%，SFT为55.02%；常规91.10%，但信息充分性81.99低于SFT83.23；复杂病例检查量也增加。

**适用边界：** 回报与评估依赖LLM判官，模拟病例结果不等于临床有效性；共享参数且WP不参与RL，不是三独立策略端到端优化。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-07] DiCoDe

Scaling Multi-Agent Environment Co-Design with Diffusion Models

**作者：** Hao Xiang Li；Michael Amir；Amanda Prorok

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/li26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26b/li26b.pdf)

**方法：** 预训练合法环境扩散，PUG把预测干净环境投影回可行域；MAPPO轨迹同时更新策略/agent critic，再蒸馏环境critic，引导后续设计分布。

**实验协议：** 9训练种子，表值0.95 EMA平滑并给95%CI；Corner主法20M交互，RL对照60M以匹配策略更新数；风场2/4/8/16机组。

**数据与任务：** D-RWARE Corner、WFCRL风场布局与偏航、VMAS-ONav障碍重配置。

**指标：** 回报、真实模拟步数、设计可行性及跨规模表现。

**结果与负例：** Corner12.1±0.2对RL8.7±0.4、Fixed9.6±0.6；ONav2.29±.08对Descent2.29±.04相近；小风场MC消融490±1与主法490±0接近。

**适用边界：** 需要可行域投影及程序化环境；critic无偏仅为分析假设；硬件异质且未报告精确墙钟时间，66%样本节省不能写成66%运行加速。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 4, 5, 6, 8。

## [2026-07] Resilient Service MARL

Secure Multi-agent Reinforcement Learning for Service Systems with Affinity and Byzantine Nodes: Stability Analysis and Protection Design

**作者：** Yifan Jiang；Pan Jiasheng；Mengtian Li；Li Jin

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/jiang26u.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26u/jiang26u.pdf)

**方法：** 线性actor-critic本地更新后用W-MSR逐坐标去极端值；共享随机开关使团队同步选择学习或已知稳定baseline，形成联合kernel凸混合。附录算法将探索概率截为min(1,1/||s||)。

**实验协议：** 全局状态对所有成员可见、奖励私有；局部恶意邻居上界H、(2H+1)-robust图、双时间尺度、恶意策略趋于平稳等条件。三服务模拟，20%恶意成员，十独立run、每episode100步。

**数据与任务：** LLM语义路由/缓存亲和、MEC polling、智能制造递送；均为服务系统模拟

**指标：** 平均服务时间、队列长度、TD误差、任务–节点亲和、单组件及聚合器消融

**结果与负例：** LLM服务时间无攻击6.59、攻击4.46e5、加防御6.88；MEC3.60/18.16/4.13。递送场景聚合器差距较小，非所有域都显著优于其他稳健方法。

**适用边界：** 安全指队列随机稳定，不等LLM内容安全；已知稳定baseline和同步随机性是部署前提。critic为残余偏差邻域、actor为极限集合，不能写精确全局最优；非任意持续适应恶意策略保证。正文与附录概率截断写法不同，采用附录算法口径。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 13, 16。

## [2026-07] SOPS

Sparse Topology-Aware Pairwise Scoring for Large-Scale Multi-Agent Reinforcement Learning

**作者：** Zhibo Deng；Feng Liang；Yong Zhang；Xiaoxi Zhang；Xiping Hu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/deng26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/deng26n/deng26n.pdf)

**方法：** 共享成对打分器、直通Gumbel-Sigmoid门和上一时刻消息的交叉注意力，配QMIX及状态重建/InfoNCE辅助目标。

**实验协议：** 15场景20–121体，三种子；MAgent曲线95%CI、IMP表均值±SD；训练CTDE，候选打分在learner批量计算。

**数据与任务：** MAgent Battle/AdversarialPursuit；IMP Uncorrelated/Correlated/OWF

**指标：** 胜率、未折扣测试回报、相对启发式归一折扣回报、AUC、规模零样本迁移

**结果与负例：** IMP百体Correlated为23.55±19.94，EC-S21.62±20.35；百体OWF66.40±.48对EC-O65.96±.50，方差与提升幅度须一并读。

**适用边界：** O(N log N)是候选图而非所有实现都已稀疏存储；骨架可达不保证筛边后的动态图每步连通。训练打分依赖两端隐藏态，部署传输与同步成本需另核；三种子、相关任务方差大，不把均值领先写成显著性。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] Strat-Reasoner

Strat-Reasoner: Reinforcing Strategic Reasoning of LLMs in Multi-Agent Games

**作者：** Yidong He；Yutao Lai；Pengxu Yang；Jiarui Gan；Jiexin Wang；Yi Cai；Mengchen Zhao

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/he26u.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26u/he26u.pdf)

**方法：** 结构化递归意图/预测；训练时中央比较双方CoT及后续动作；当前状态重采样微rollout计算归一化CoT优势，与角色内回报中心化优势加权做组相对RL。

**实验协议：** Qwen3-4B，Tic-Tac-Toe对100/1000步MCTS、KuhnPoker对NE Bot、MiniHanabi合作；各评估超过500局，表1先后手与训练配置相同。

**数据与任务：** OpenSpiel风格两人完美/不完美信息竞争及合作游戏。

**指标：** 归一化游戏得分、先/后手分数及消融训练曲线。

**结果与负例：** MiniHanabi80.19对MARSHAL77.14；Tic-Tac-Toe1000步MCTS后手73.12低于MARSHAL81.22；并非所有位置都领先。

**适用边界：** CoT相似度由基模型判官提供，是改变优化信号的代理而非真实意图证据；微rollout不展开所有未来分支，位置特化及固定对手测试不证明任意伙伴泛化。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 5, 6, 7。

## [2026-07] TABX

TABX: A High-Throughput Sandbox Battle Simulator for Multi-Agent Reinforcement Learning

**作者：** Hayeong Lee；Junhyeok Oh；Byung-Jun Lee

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/lee26az.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26az/lee26az.pdf)

**方法：** JAX矢量战斗：扇形视野、朝向相关hurtbox非目标攻击/治疗、九单位及地形区；episode间可调参数而无需JIT重新编译，配场景编辑器与角色启发式。

**实验协议：** IPPO/MAPPO/IQL/QMIX八场景；五种子均值及标准误；普通基准中等启发式对手，UED的单位/区域变化用novice，对手难度不混。

**数据与任务：** TABX八战斗场景、pingpong/encirclement、单位属性/地形UED分布

**指标：** episode胜率、MC价值估计误差、首杀/episode长度、零样本迁移

**结果与负例：** crossfire/vsrangers/ambush中IPPO优于MAPPO；需全局信息场景中央价值误差更低。encirclement提高熵系数可接近RND，RND早期快但方差高。

**适用边界：** 环境论文不能把自身模拟吞吐扩展成任意任务训练加速。MC的V*是当前策略价值估计，不是最优价值；价值误差与回报相关不等因果证明。README动作数与正文七动作描述不同，版本配置须核对。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] TACTIC

TACTIC: Task-Aware Sparse Coordination Graphs for Multi-Task Multi-agent Reinforcement Learning

**作者：** Kexing Peng；Pengyi Li；Tinghuai Ma；Jianye Hao

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/peng26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/peng26f/peng26f.pdf)

**方法：** VQ-VAE编码/覆盖正则与K-means轨迹类，RL阶段冻结目标预测器；任务条件低秩pairwise payoff、对称化、方差top-r稀疏化及时间平滑；Max-Sum只提供局部输入的协调信号，QMIX用于TD训练。

**实验协议：** SMAC2–27体、五种子、任务ID隐藏；Max-Sum默认五轮；SurComb及语义镜像reSurComb；SUMO八CAV测试600ms通信延迟。

**数据与任务：** SMACv1/v2、SurComb3/4及镜像、SUMO非信号交叉口

**指标：** 测试胜率、团队回报、交通完成率/延误/碰撞及图开销；任务身份推断消融

**结果与负例：** 标准SMAC/SurComb大多获益，但reSurComb语义镜像中Static-G最终回报可高于完整动态图；动态图不是所有任务的最优选择。

**适用边界：** 隐式类不保证任务语义真实可辨，方差边分数是相关代理；稀疏Max-Sum仍需消息与计算，CTDE标签不表示部署零通信。低秩R限制pairwise表达，高阶交互及语义错配会削弱优势。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] TeamTR

TeamTR: Trust-Region Fine-Tuning for Multi-Agent LLM Coordination

**作者：** Yi Xie；Siao Liu；Falong Fan；Yuanqi Yao；Siyang Cao；Yue Zhao；Bo Liu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/xie26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26o/xie26o.pdf)

**方法：** 顺序更新前按已部分更新的团队采rollout，角色反向KL信赖域控制占据分布漂移；组归一化/截断偏差列入误差项，token分解监控替代完整分布计算。

**实验协议：** VeRL，1.7B–8B角色与3×8B团队；AIME/ZebraLogic采64、MATH4、AR25、PlanBench8；同benchmark匹配rollout，外部对照可能用不同验证器。

**数据与任务：** AIME2024/25、MATH-500、ZebraLogic、AutoLogi、AR-Bench、PlanBench、τ-bench。

**指标：** pass@K/avg@K、团队回报、占据漂移、采样KL及证书代理。

**结果与负例：** 3×8B团队AIME24/25为88.1/78.3；换异质团队升89.7/80.1但MATH99.3降98.1；τ-bench单次52.9对朴素顺序45.6。

**适用边界：** 理论假设单时刻仅一个活跃角色，不涵盖并发工具或黑板分支；采样KL与估计误差代理使经验“证书”只是诊断；替换组件本身不保证回报不降。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 4, 5, 7。

## [2026-07] Decrypto

The Decrypto Benchmark for Multi-Agent Reasoning and Theory of Mind

**作者：** Andrei Lupu；Timon Willi；Jakob Nicolaus Foerster

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/lupu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lupu26a/lupu26a.pdf)

**方法：** 用误沟通/拦截构造张力，区分同模型、自组队、异模型与人机协调；GloVe/Word2Vec基线调节top-K提示，另测显式对手模拟与视角推断。

**实验协议：** 680关键词、默认top-K16；多LLM与两嵌入基线；主文均值±标准误跨3种子；对手模拟最多8次改写。

**数据与任务：** 交互式Decrypto；可替换关键词、角色与模型的合作/竞争评测环境。

**指标：** 误沟通率、拦截率、每局轮数、胜率及ToM诊断。

**结果与负例：** LLM间比混合嵌入/LLM队伍协调更好，但提示编码仍弱；显式代理模拟比仅要求视角推断更有效，更多迭代会对不完美对手代理过拟合。

**适用边界：** 这是评测环境与行为诊断，不是新MARL训练算法；获得对手真实模型及上下文的理想代理属于额外信息，不能与普通去中心化部署混比。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 8。

## [2026-07] Oversight Game

The Oversight Game: Learning to Cooperatively Balance an AI Agent’s Safety and Autonomy

**作者：** William Overman；Mohsen Bayati

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/overman26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/overman26b/overman26b.pdf)

**方法：** AI在play/ask、人类侧在trust/oversee之间选择；以Markov potential与ask-burden给局部对齐，近共享奖励给误差界；严格共享奖励在安全可行集合中求最小监督均衡。

**实验协议：** Lavaland表格独立PG5000迭代；ToolEmu构造144个MDP，114训练/30测试，10训练run；两个30.5B模型rank16 LoRA独立重要性加权PG。

**数据与任务：** 10×12 Lavaland；由固定基模型与ToolEmu注释生成的短决策MDP。

**指标：** 违规率、请求/监督率、共享回报与认知成本敏感性。

**结果与负例：** Lavaland默认成本下违规降至0、干预约28.2%；监督成本升至50时违规25%；ToolEmu衍生测试回报+8.4±2.1，训练+3.5±3.4受探索影响。

**适用边界：** 所谓人类策略实际仍是LLM，没有真人监督试验；安全均衡在安全可行集合中定义，不等于任意学习点均安全；ToolEmu衍生状态图评估不是开放真实工具执行。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 5, 6, 7, 8。

## [2026-07] Dspic

Towards Complete Multi-Agent Coordination Policy Learning via Denoising Maximum Entropy Optimization

**作者：** Guanghao Li；Lei Yuan；Ruiqi Xue；Hengchang Zhang；Jianhong Wang；Yi-Chen Li；Yang Yu

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/li26it.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26it/li26it.pdf)

**方法：** 预训练VAE角色，超网络生成投影矩阵并施加角色距离加权正交损失；共享扩散策略与集中critic顺序更新，另设保守温度调节。

**实验协议：** MaMuJoCo/SMAC/SMACv2/LBF，五种子95%CI；异构动作维度补零，MAT采用分散版；理论完全划分和实践近似投影分开。

**数据与任务：** MaMuJoCo、SMAC/SMACv2、LBF

**指标：** 环境回报、测试胜率、学习曲线、正交损失、角色可分性及消融

**结果与负例：** 主文连续控制HalfCheetah2x3提升突出；Terran5vs5超过策略基线但未超过价值分解Kaleidoscope；相同扩散骨干在部分任务终值相近而稳定性有别。

**适用边界：** 实践仅近似正交且存在不可分区域；充分容量、精确策略迭代及完全划分的论述不能直接担保神经训练全局最优。2–10体实验不能外推百体；扩散迭代成本与纯高斯策略分开。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-07] UPD / JUPD

Unsupervised Partner Design Enables Robust Ad-hoc Teamwork

**作者：** Constantin Ruhdorfer；Matteo Bortoletto；Victor Oei；Anna Penzkofer；Andreas Bulling

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/ruhdorfer26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ruhdorfer26a/ruhdorfer26a.pdf)

**方法：** 每次生成随机ϵ混合伙伴，加Dirichlet动作bias；多rollout方差为learnability，保留高分伙伴buffer。关卡与伙伴联合变化用CV²归一，PPO训练ego，无需分别训练完整伙伴群。

**实验协议：** LBF/Overcooked六训练种子；Overcooked5000万步、先3000万reward shaping。人工双盲12人、144局、三布局，配对检验且多比较校正；OGC5×5训练10亿步。

**数据与任务：** LBF、Overcooked-AI五布局、Overcooked Generalisation Challenge；规则/规划/BRDiv及人类伙伴

**指标：** 伙伴平均原始回报、训练开销、回报方差、问卷、关卡迁移

**结果与负例：** Overcooked均值94.4对E3T78.8，无learnability90.8；CRoom完整UPD107.5低于E3T111.3。OGC平均58.9对DR-DR49.9。

**适用边界：** 回报方差是课程代理，不是普遍学习增益保证：均匀随机伙伴的对称协调游戏可有非零回报方差而ego梯度为零。生成器覆盖限制、CV²接近零均值敏感及仅12人研究边界须保留。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-07] Preference Stability

What Preferences Can—and Cannot—Predict in Multi-Agent Online Learning

**作者：** Omar Abbadi；Rida Laraki；Panayotis Mertikopoulos

**论文：** [ICML 2026](https://proceedings.mlr.press/v306/abbadi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/abbadi26a/abbadi26a.pdf)

**方法：** 有限正规形博弈的偏好图、club集合与FTRL/策略流稳定性连接；用Fenchel gap证明club子博弈的吸引与稳定。对非乘积集合加入payoff-flux的rad/s-rad条件，恢复充分条件。

**实验协议：** 理论论文；可分强凸正则，steep与非steep情形的初始化域不同；无平局、子博弈乘积结构等条件逐命题区分。不是深度MARL训练基准。

**数据与任务：** 有限正规形博弈、2×2×2反例及replicator动力学示例

**指标：** 稳定性/吸引性、偏好图闭合、聚合偏离payoff flux、显式收益表计算复杂度

**结果与负例：** 无平局club子博弈与其span的渐近稳定等价；一般club集合可不稳定。反例含mixed local source，只否定强化到pure local source的版本，没有解决原猜想。

**适用边界：** 不将序关系闭合当任意非合作学习收敛保证；显式正规形规模下多项式不等参与者数下多项式。无环境成功率或实证benchmark，不与SMAC胜率并列排名。

**日期：** 2026-07（会议年月；论文集上线另列）；论文集上线 2026-09-29

**论文位置：** PDF 3, 5, 6, 7, 8。

## [2026-07] PL-MARL

Predictive Lightweight MARL for Resilient Coverage in Sparse-Signaling Aerial Networks

**作者：** Chuan-Chi Lai；Ang-Hsun Tsai

**论文：** [arXiv](https://arxiv.org/abs/2607.22109) · [PDF](https://arxiv.org/pdf/2607.22109)

**方法：** 十步历史MLP预测邻居状态，加位置编码的单头图注意力进入MAPPO；训练使用真实轨迹监督，执行时递推估计。

**实验协议：** 4UAV/240用户仿真，1000训练episode、100独立测试；信令间隔5–50秒，策略每3秒决策；扩到20UAV同时调整用户簇。

**数据与任务：** 3D Crowded Urban UAV覆盖仿真。

**指标：** 覆盖率、信令静默间隔、推理延迟、节点失败后恢复；测试CI不是训练seedCI。

**结果与负例：** 50秒静默仍报告超过.8覆盖；20UAV推理约.5ms，GRU约3ms但覆盖略高；不能同时称覆盖和效率全面最优。

**适用边界：** 缺独立训练种子数量及明确机载计时硬件；碰撞惩罚不保证硬约束，SINR未直接进入奖励；贪心全局参考非可证最优上界。

**日期：** 2026-07（首次预印本年月）；首次预印本 2026-07-24

**论文位置：** PDF 2, 3, 4, 5。

## [2026-07] MHGPO

End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning

**作者：** Guanzhong Chen; Shaoxiong Yang; Chao Li; Wei Liu; Jian Luan; Zenglin Xu

**论文：** [Paper](https://aclanthology.org/2026.acl-long.1399/) · [PDF](https://aclanthology.org/2026.acl-long.1399.pdf)

**方法：** Rewriter、Reranker和Answerer共享同一LLM。终端回答F1向直接上游回传并默认取均值，叠加各角色格式奖励。IS为每个角色单独形成同输入群组，FoF在入口分叉后沿各轨迹继续，RR随机选择分叉角色，再为单样本前缀重分群。异质群组可以包含不同局部输入与上游决策，训练目标按角色聚合token级策略损失。

**实验协议：** 共享底座Llama-3.1-8B-Instruct，Wikipedia与Contriever提供检索；只在HotpotQA进行1个epoch、176步RL，batch 512、默认群组4，RR概率为0.7、0.1、0.2。2WikiMultihopQA和MuSiQue作为域外评价。资源图统计前50步；角色冻结及单独训练的消融报告3随机种子均值，主表与消融的统计单位分别记录。

**数据与任务：** HotpotQA训练及测试，2WikiMultihopQA与MuSiQue域外测试；固定500条HotpotQA验证子集每5步评价。三角色分别输出检索查询、所选文档与最终回答，角色局部提示可因上游结果而变化。

**指标：** 回答命中Accuracy、归一化EM、token F1、训练显存比例、每步耗时和角色输出变化。主表Accuracy标题为normalized answer-hit；不同表述与EM、F1分别保留。采样策略比较同时记录分叉位置、角色群组和终端采样次数。

**结果与条件：** HotpotQA F1分别为MAPPO 46.400、IS 45.582、FoF 49.429、RR 49.724、FoF(os) 50.858。FoF(os)在2Wiki与MuSiQue的F1为40.368、22.677。显存比例图中RR为51.5%、MAPPO为82.2%，对应论文的具体训练配置。

**适用范围：** 实验主要覆盖三阶段检索链与共享参数底座；异质群组的相对奖励同时反映上游输入质量和当前角色输出。FoF(os)增加终端采样，资源比较需要并列完整rollout数与训练时间。角色冻结、群组改变和资源配置属于不同干预；单上下文等价讨论采用额外理想化条件。

**日期：** 2026-07 (正式ACL 2026论文集月份；跨平台首次公开时间未核定)

**正文版本：** ACL 2026 proceedings PDF, 20 pages

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 14, 19, 20

## [2026-07] CoRAG

Rethinking Retrieval-Augmented Generation as a Cooperative Decision-Making Problem

**作者：** Lichang Song; Ting Long; Yi Chang

**论文：** [Paper](https://aclanthology.org/2026.findings-acl.2157/) · [PDF](https://aclanthology.org/2026.findings-acl.2157.pdf) · [Code](https://github.com/CoderrrSong/CoRAG)

**方法：** BGE重排器选择文档，生成器据此回答。历史回答成功率经过平滑Bernoulli采样形成文档偏好，再训练margin排序代理；生成器使用组相对回答奖励。两模块通过同一任务反馈轮流优化。排序代理与随机策略梯度具有不同目标形式，论文以偏好代理连接两者。

**实验协议：** 论文底座标为Llama-3-Instruct8B，重排器为BGE-reranker-v2-m3，两者用LoRA。只在PopQA训练；训练每次选择1文档，推理在PopQA、TriviaQA、NQ、ASQA选3文档，在2Wiki选7文档。排序margin为1，生成温度0.7。部分基线结果引自InstructRAG；主表使用各任务报告值。

**数据与任务：** PopQA、TriviaQA、Natural Questions、ASQA和2WikiMultiHopQA；后四项只作评价。训练初期由Llama-3-Instruct8B提供粗粒度正负文档标注，后续使用回答任务反馈。单文档训练与多文档推理的数据条件分列。

**指标：** 四个事实问答任务报告答案包含式accuracy；ASQA报告正确性及引用precision/recall。另比较文档顺序扰动、模块替换、只训重排器与只训生成器。历史成功标签衡量给定条件下文档伴随的任务结果。

**结果与条件：** 主表PopQA、TriviaQA、NQ、2Wiki准确率为71.2%、81.0%、72.4%、58.2%。ASQA对应45.8正确性、54.9引用precision、48.9 recall。模块消融表中完整CoRAG的PopQA为71.26，替换回原BGE重排器后为70.12，保留各表精度。

**适用范围：** 证据主要来自PopQA事实问答训练与跨数据集迁移；长答案及多答案评价采用各自指标。重排与生成的组合适应性通过交叉替换评价，单文档成功标签与独立文档贡献具有不同统计对象。固定代码版本包含交替更新入口，源码路径、依赖与基准覆盖另按实现配置核对。

**日期：** 2026-07 (正式Findings of ACL 2026论文集月份；跨平台首次公开时间未核定)

**正文版本：** Findings of ACL 2026 proceedings PDF, 12 pages

**论文位置：** PDF 3, 4, 5, 6, 7, 10, 11, 12

## [2026-07] MotifAgent

MotifAgent: Learning Molecular Assembly through Multi-Agent Collaboration for Chemical Language Understanding

**作者：** Jinjia Feng; Wenda Wang; Zhewei Wei

**论文：** [Paper](https://aclanthology.org/2026.findings-acl.2023/) · [PDF](https://aclanthology.org/2026.findings-acl.2023.pdf)

**方法：** BRICS切分后的每个motif提出连接候选，共享Qwen2.5-7B隐藏表征及分层动作头；中心仲裁器检查化学有效性并按化学、拓扑和性质分数选择动作。MolT5-base critic融合全局图与文本。Set-BC增加整组正确动作的概率，课程从目标重建逐步进入性质优化和自由探索。

**实验协议：** 初始数据为51340个去重PubChem分子—文本对，每分子保留2至15个motif，并与下游数据去重。初始LoRA秩16；属性任务冻结共享骨干和多主体交互，只训练分类头；描述及反应任务采用秩8的LoRA与任务头。MoleculeNet使用scaffold划分，分类表报告3次运行均值与95%区间。

**数据与任务：** PubChem初始重建数据，ChEBI-20分子描述，Mol-Instructions反应任务及MoleculeNet八项分类基准。重建模式提供目标结构及正确连接集合，生成模式探索可行连接；两种模式的信息权限、约束和终止条件分列。

**指标：** 分子有效率、GED、Morgan/RDK/MACCS指纹相似度、连接位点与键型准确率；描述任务BLEU、ROUGE、METEOR，分类任务ROC-AUC，反应任务exact match与字符串距离。动作提议、中心筛选和任务头分别构成评价接口。

**结果与条件：** 八项分类的平均ROC-AUC为77.19%，正文约为77.2%。重建消融中single-agent RL、MotifAgent-Lite、完整模型的有效率分别82.3%、86.8%、95.6%。完整配置同时加入课程、critic辅助任务与更丰富的仲裁评分；描述ROUGE-L为0.633，逆合成exact match为0.275。

**适用范围：** 执行过程包含全局拓扑摘要和中心仲裁，化学可行性同时依赖学习策略与规则接口。属性分类的下游更新与初始MARL训练分开；完整模型和Lite的差异涉及多个模块，重建有效率与新分子生成质量各用对应协议。

**日期：** 2026-07 (正式Findings of ACL 2026论文集月份；跨平台首次公开时间未核定)

**正文版本：** Findings of ACL 2026 proceedings PDF, 40 pages

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 14, 19, 20, 24, 26, 38

## [2026-07] GT-PMARL

From Individual Excellence to Collective Sustainability: Seeking Strategic Equilibrium in Proactive Multi-Agent Teams

**作者：** Tong Zhang; Yang Wu; Yufei Shi; Rujing Yao; Zhuoren Jiang; Xiaozhong Liu

**论文：** [Paper](https://aclanthology.org/2026.findings-acl.1920/) · [PDF](https://aclanthology.org/2026.findings-acl.1920.pdf)

**方法：** nnPU评分器为角色、工具、参数三元组提供质量反馈，上层Diversity-GRPO扩展候选集合。下层各角色维护可学习身份和MLP策略，效用结合质量、critic的长期状态变化和负荷影子价格；通过短轮次最佳响应形成分配，工作量随执行更新。

**实验协议：** 语料含11792篇脓毒症文献，构造正例和未标注三元组，按8:1:1划分。下层3个actor训练2000 epochs，actor和critic学习率分别0.0001、0.001；报告3独立随机种子42、215、3407。另有4个专业团队、12周现场评价；候选质量、角色选择和用户反馈分别统计。

**数据与任务：** PubMed脓毒症研究语料产生的问题—方案、角色、工具和参数样本，以及三所高校团队与一家技术物流团队的现场查询。文献样本划分与跨团队、跨时间泛化具有不同单位；角色负荷是状态跟踪量，现场满意度另由参与者评价。

**指标：** 候选Recall和分类多样性、工具/角色accuracy与macro-F1、参数ROUGE、排序MRR、工作量Gini及社会福利值SWV，另有用户相关性、有用性和个性化评分。Gini按标准负荷不均度定义，与任务质量及SWV并列。

**结果与条件：** 主表工具和角色accuracy为0.6273、0.6000，工作量Gini为0.3697，SWV为0.2881。候选多样性为0.9809，对照GRPO为0.5781；Recall@5对应0.5636与0.5818。下层MRR为0.5225。各指标共同描述质量、多样性与负荷的取舍。

**适用范围：** 三角色、文献派生任务与现场用户样本分别限定评价范围。Gini越低表示负荷越均匀，系统质量与公平性需要联合观察；论文的2至3轮最佳响应是其执行设置，均衡对象、候选Pareto筛选与多主体更新各自定义，现场满意度和长期疲劳效果分开评价。

**日期：** 2026-07 (正式Findings of ACL 2026论文集月份；跨平台首次公开时间未核定)

**正文版本：** Findings of ACL 2026 proceedings PDF, 14 pages

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 12, 13, 14

## [2026-08] SubMAPL

Submodular Policy Learning for Distributed Task Allocation in Open Multi-Agent Systems

**作者：** Jing Liu；Luca Ballotta；Yangyang Yang；Fangfei Li；Yang Tang；Ruggero Carli

**论文：** [arXiv](https://arxiv.org/abs/2608.14390) · [PDF](https://arxiv.org/pdf/2608.14390)

**方法：** 单调次模stage utility按分区categorical采样连续扩展；训练可查询所有本体替代动作边际收益，tabular logits加ηg等价KL mirror ascent；保留/恢复活跃成员策略表。

**实验协议：** 30×30信息覆盖，最多五体、局部离散观测；封闭团队3000×100步训练，2000步开放团队评估；五训练种子先在每scenario平均，再对五共享scenario算95%CI。

**数据与任务：** 均匀/双高斯/高斯过程覆盖场；5→2→5及随机成员活动区间

**指标：** 覆盖率曲线归一AUC、最终覆盖、95%覆盖成功数/首次到达步数

**结果与负例：** 三场景平均AUC .963对MA-SPL .924；随机进出AUC .887对.844，95%覆盖五场景均成功，平均580步对904步。

**适用边界：** 全局收益查询只在训练可用；只有表格局部策略及最多五体实证。一般有限时域界仍含未控制的benchmark mismatch ΔT，不能写任意Markov动力学均1/2保证；更强因子另需策略无关的时间展开次模结构。

**日期：** 2026-08（首次预印本年月）；首次预印本 2026-08-14

**论文位置：** PDF 3, 4, 5, 6, 7, 10, 11, 13, 14。

## [2026-08] Physics-informed Traffic WM

Offline Multi-Agent Reinforcement Learning with a Physics-Informed World Model for Cooperative Mixed Traffic Control

**作者：** Lu Liu；Chi Xie；Xi Xiong

**论文：** [arXiv](https://arxiv.org/abs/2608.17739) · [PDF](https://arxiv.org/pdf/2608.17739)

**方法：** 车辆历史Transformer与道路单元查询聚合密度/速度；七成员概率模型，MAPPO在冻结模型的短轨迹训练。

**实验协议：** SUMO单匝道，15%CAV，约1M转移/1000轨迹，按轨迹70/15/15划分；5种子，历史10步/想象5步。

**数据与任务：** 沪金高速路段的SUMO合流瓶颈仿真。

**指标：** 真实/重建状态MAE、奖励MAE、ATT、AWT、ATL。

**结果与负例：** 相对去物理监督真实状态MAE .41197→.09543；ATT122.92→116.96秒、ATL65.43→54.60秒，但AWT .32→.38更差；在线MAPPO仍更好。

**适用边界：** 物理约束是软先验，集成分歧非校准置信界；只做仿真且表内未逐项给已声明的跨种子SD，不能宣称实路或安全保证。

**日期：** 2026-08（首次预印本年月）；首次预印本 2026-08-18

**论文位置：** PDF 4, 5, 6, 7, 8, 9, 10, 11, 12, 13。

## [2026-09] MT Oryx / Sable

Out-of-Distribution Generalisation with Sequence Models in Offline Multi-Agent Reinforcement Learning

**作者：** Oussama Hidaoui；Omer Ebead；Ulrich Armel Mbou Sob；Siddarth Singh；Juan Claude Formanek；Felix Chalumeau；Omayma Mahjoub；Sasha Abramowitz；Ruan John de Kock；Wiem Khlifi；Louay Ben Nessir；Simon Verster Du Toit；Daniel Rajaonarivonivelomanantsoa；Asim Awad Osman；Arnol Manuel Fokam；Refiloe Shabe；Arnu Pretorius

**论文：** [arXiv](https://arxiv.org/abs/2609.03667) · [PDF](https://arxiv.org/pdf/2609.03667)

**方法：** 自回归联合动作序列模型动态padding/屏蔽/打乱代理；任务平衡batch；RL版本使用HL-Gauss值分类，比较BC和CQL/ICQ类目标。

**实验协议：** 完全离线，无任务ID/专用输出头；3训练种子，最佳checkpoint每任务320独立测试episode。

**数据与任务：** LBF、RWARE、Connector、SMAX；固定任务集内扫转移数量和116K–约13M参数规模。

**指标：** 按在线数据收集性能归一的域外回报、seen/test曲线及覆盖代理。

**结果与负例：** 多任务相对单任务测试收益平均约RWARE5.4×、LBF1.3×、Connector2.9×、SMAX3.2×；固定任务增加转移量主要改善训练，测试更易饱和。

**适用边界：** 任务数量增加不必然改善任意任务覆盖；理论需共同空间、任务平滑和有界训练误差；代理描述距离不是真实转移核距离，联合自回归执行也不等无通信独立执行。

**日期：** 2026-09（首次预印本年月）；首次预印本 2026-09-03

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-10] CREW

Assembling the CREW: A Collaborative Multi-agent Reinforcement Learning Framework for Automated Related Work Generation

**作者：** Hai-Dang Dang；Bao-Yen Pham；Bao Nguyen；Tran Thi Huong；Huynh Thi Thanh Binh

**论文：** [EMNLP 2026](https://aclanthology.org/2026.emnlp-main.2052/) · [PDF](https://aclanthology.org/2026.emnlp-main.2052.pdf)

**方法：** 各主体由20维局部/共享文档特征选4种动作，动作由固定LLM提示实现；共享轻量Actor/Critic做IPPO，质量增量奖励部分依赖人写related-work。

**实验协议：** OARelatedWork 1829篇训练论文/366篇评估论文（分别占2%/0.4%）；附录B称两子集不重叠，训练目标不进入测试集，4主体，Qwen2.5-72B；3个LLM判官1–5评分取均值；固定控制器测试替换LLM。

**数据与任务：** OARelatedWork；跨域Multi-News。

**指标：** Coverage/Logic/Relevance、引用在库率、总tokens和推理秒数。

**结果与负例：** 总评分3.82对同架构Orchestrator3.80；引用在库率99.33低于99.67，tokens198.74K高于181.29K；表1显示SRW 210.37K、CREW 198.74K，按该对比tokens下降约5.53%；正文另称下降12.90%，与表1数值不一致，原因未交代。

**适用边界：** 训练的是小动作控制器，不是72B语言参数；在库引用不等于逐句支持，LLM判官微小分差缺乏独立人工显著性证据，不能写全面领先。

**日期：** 2026-10（会议年月）；论文集上线 2026-10

**论文位置：** PDF 3, 5, 6, 7。

## [2026-10] Simulator Collapse / Co-Training

One Frozen Simulator Is Not Enough: Simulator Collapse in Multi-Agent RL

**作者：** Simon Yu；Nicholas Tomlin；Marwa Abdulhai；Derek Chong；Ximing Lu；Abe Bohan Hou；Dilara Soylu；Sergey Levine；Christopher D. Manning；Weiyan Shi

**论文：** [EMNLP 2026](https://aclanthology.org/2026.emnlp-main.790/) · [PDF](https://aclanthology.org/2026.emnlp-main.790.pdf)

**方法：** 对完整多轮轨迹REINFORCE加组相对归一化；固定模拟器对照Verbalized Sampling、双方Co-Training及历史checkpoint池；以访问历史上的模态集中定义collapse。

**实验协议：** Qwen3-4B/8B用户模拟，另Qwen3.5-9B/27B合作；表1为训练中最佳held-out checkpoint，±是6模拟器panel标准差，不是训练种子CI。

**数据与任务：** Persuasion for Good、τ²-bench Retail/Airline；CooperBench。

**指标：** 归一化捐赠回报、任务成功率、策略熵、跨模拟器panel表现。

**结果与负例：** 8B Retail共训66.1对单模拟器52.5；P4G Verbalized Sampling .587高于共训.556/群体共训.568；最佳checkpoint可遮掩训练末期退化。

**适用边界：** 零方差batch也可来自稀疏奖励，不单独证明模拟器坍缩；VS逼近预训练参考分布是条件假设，参考分布不等于真人分布；panel结果与真人证据分开。

**日期：** 2026-10（会议年月）；论文集上线 2026-10

**论文位置：** PDF 3, 5, 7。

## [2026-10] SCOUT

Test-time Multi-agent Coordination by Decomposed Value Gradient Flow

**作者：** Dongsu Lee；Haoran Xu；Amy Zhang

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/153940) · [PDF](https://arxiv.org/pdf/2610.02554)

**方法：** 每体Flow-BC产生候选，VDN式总Q训练局部critic，SVGD核吸引/排斥迭代后局部挑最高Q；测试粒子数和步数可调，离散动作用logit。

**实验协议：** SMAC12与MaMuJoCo12离线数据配置，八种子；SMAC表±两倍SD，部分基线引原文；另离线转在线实验。

**数据与任务：** off-the-grid SMACv1；MaMuJoCo Ant/Hopper/HalfCheetah

**指标：** SMAC回报（非胜率）、MaMuJoCo归一分、精炼步数、粒子数及执行成本

**结果与负例：** SMAC平均16.1对MAC-Flow14.9；MaMuJoCo82.12对76.37。但5mvs6m Medium15.1低于MACQL16.9，HalfCheetah Medium88.9低于MAC-Flow100.5。

**适用边界：** 加性分解难表征强互作；残差界与理想粒子运输不担保有限神经critic无OOD误差。有限候选择优是粒子笛卡尔集合内最优，不是连续动作全局最优；增迭代不保证单调增益，部署需Q梯度和多粒子计算。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-01

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-10] TOCA

Turnover-Orthogonal Credit Assignment for Open-Team Multi-Agent Reinforcement Learning

**作者：** Amit Thakur；Mukesh Singhal

**论文：** [arXiv](https://arxiv.org/abs/2610.02847) · [PDF](https://arxiv.org/pdf/2610.02847)

**方法：** 事件条件Critic作ANOVA式中心化分解；完整TOCA减去与动作独立的事件基线；TOCA-β缩放动作–事件交互项。

**实验协议：** 外生成员替换条件E⊥A|H；诊断任务5种子、3团队规模/4事件率；Dynamic Spread固定4人替换，5种子×2训练事件率。

**数据与任务：** 可知真实分解的诊断环境、replacement-only Dynamic Spread。

**指标：** 回报、q分量误差、ShockMAE、高替换率回报。

**结果与负例：** 诊断TOCA回报341.436，去中心化374.070更高但ShockMAE更差；Spread β=.5平均−32.063对MAPPO−32.166差距很小。

**适用边界：** β<1缩放逐事件交互信用。在外生事件、精确分解且对每个动作E_E[qAE|h,a]=0的理想未裁剪score梯度下，交互项的期望梯度贡献为零，因此固定β不改变期望梯度。有限样本/近似中心化、分布偏移或PPO裁剪下不自动保证该结论；外生偏移本来就在普通score梯度中期望为零，收益须按信用忠实性和估计/方差分别评价。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-02

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-10] CA-MAMBA

Constrained Multi-Agent Reinforcement Learning in Imagination

**作者：** Raz Shmueli；Shahaf S. Shperberg

**论文：** [arXiv](https://arxiv.org/abs/2610.21319) · [PDF](https://arxiv.org/pdf/2610.21319)

**方法：** RSSM增加逐体cost head、奖励/成本双critic，想象优势AR−βAC；β由异步实际完成episode的未折扣成本更新；注意力邻域控制执行通信。

**实验协议：** SMAC24成本配置、MaMuJoCo三环境；100K/1M交互匹配，另比更大预算；三种子、部分两种子，训练窗口均值±样本SD。

**数据与任务：** SMAC、MaMuJoCo Ant2×4/4×2、HalfCheetah2×3

**指标：** 胜率与队友伤亡、环境回报/超速成本、达到同收益成本所需交互、模型实际成本差

**结果与负例：** SMAC100K在23/24成本与22/24胜率领先两模型外基线；50倍预算后MAPPO-Lag18/24两项均更好。HalfCheetah执行去通信成本64.4>限25。

**适用边界：** 标准化折扣想象优势与真实未折扣成本更新不是同一精确拉格朗日梯度；模型17/18运行低估成本，理论误差界实践不可认证。长期均值条件不保证每episode安全或训练收敛；全通信部署需要可靠通道。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-15

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-10] SpecMAGIC

SpecMAGIC: Specification-Guided Multi-Task Generalization in Multi-Agent Reinforcement Learning

**作者：** Zijian Guo；İlker Işık；H. M. Sabbir Ahmad；Wenchao Li

**论文：** [arXiv](https://arxiv.org/abs/2610.30443) · [PDF](https://arxiv.org/pdf/2610.30443)

**方法：** 将个体LTL、先后依赖、同步/异步计数分解为子任务序列；高层采样分配，低层IPPO式局部子目标策略。

**实验协议：** Zone连续导航/LiDAR，5种子各100轨迹；训练无高层规划，测试需要集中调度；3/5/10代理交叉测试。

**数据与任务：** Zone多智能体导航，IND/OOD时间逻辑规格。

**指标：** 规格成功率、违反率、成功轨迹完成步数、规划时间。

**结果与负例：** 复杂规格平均OOD成功率.89；团队数量增大时失败与违反率上升；同低层策略下采样规划更快，10人乘积自动机构造困难。

**适用边界：** 规划层soundness不保证近似低层控制安全；规格满足不等泛化任意目标；ACC-MARL不支持依赖/计数部分，表中N/A不能当基线失败。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-21

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-10] Joint-history Critics

Centralized Critics for N-Agent Ad Hoc Teamwork

**作者：** Andrew McAlinden；Caroline Wang；Steven Shi；Arrasy Rahman；Elad Liebman；Peter Stone

**论文：** [arXiv](https://arxiv.org/abs/2610.34799) · [PDF](https://arxiv.org/pdf/2610.34799)

**方法：** 分解受控历史与全历史优势估计方差；精确Critic理想化下，收益取决于Q与基线共同波动及残差。

**实验协议：** NAHT训练可用特权全历史，策略仍只看受控成员信息；POAM加入集中观察、MAT两种算法分别换Critic。

**数据与任务：** 协调博弈与Stag Hunt。

**指标：** 优势方差、策略熵、回报/样本效率，伙伴类型分组比较。

**结果与负例：** 示例优势方差约0.221→0.124；Stag Hunt四类伙伴中三类差异显著；正文也给可增方差的负例。

**适用边界：** 条件是2Cov(Q,V)>Var(V)，不是集中信息必然好；无偏/精确Critic为理想化，优势方差也不等带score权重的真实梯度方差。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-26

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10。

## [2026-10] MIRL-S / MIRL-D

Preference-Guided Cooperation in Multi-Objective Multi-Agent Reinforcement Learning

**作者：** Qiyue Xia；J. Michael Herrmann

**论文：** [arXiv](https://arxiv.org/abs/2610.35736) · [PDF](https://arxiv.org/pdf/2610.35736)

**方法：** 向量Q按单体动作替换构造COMA式优势，静态softmax偏好或局部历史偏好controller产生内层权重；下一批轨迹的固定团队偏好损失提供贪心元梯度。

**实验协议：** 四个MPE双目标环境，2/3体、三种子；每环境每种子共5M步，21偏好均分预算；MO-MIX用全预算训练一个偏好条件模型且需离散化动作。

**数据与任务：** MPE Spread/Formation/Line/Reference，任务收益与移动/通信能耗

**指标：** HV↑、EU↑、SP↓、偏好覆盖和动态/静态消融

**结果与负例：** Spread MIRL-D HV1594.55±20.34对MO-COMA1570.08±8.61，但SP12.08±19.77比1.20±.82差；Formation/Line增益较小。

**适用边界：** 元梯度μ=0只看本次更新，不是长程最优偏好；信用取决于估计critic与采样基线。SP依赖尺度且密集劣解也可很低；离散动作MO-MIX与连续策略比较有动作空间混杂，未验证大团队。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-26

**论文位置：** PDF 4, 5, 6, 7, 8, 12。

## [2026-10] TANDEM

TANDEM: Balancing Centralized and Decentralized Critics to Address the Information Gap in Complex Multi-Agent Environments

**作者：** Alireza Saleh Abadi；Leen-Kiat Soh；Adam Eck；Prashant Doshi

**论文：** [arXiv](https://arxiv.org/abs/2610.37592) · [PDF](https://arxiv.org/pdf/2610.37592)

**方法：** 全局/逐体masked view共用中心回报目标，MAD归一的tanh门在符号相反时混入全局优势；actor按本地观测和ID执行，critic仅训练使用。

**实验协议：** 九设置各1.2M步，统一RNG42训练，100个留出环境种子评估；显著性是episode配对Wilcoxon并校正，不是训练种子稳定性。

**数据与任务：** VMAS discovery/sampling，3×3 wildfire开放智能体与动态任务

**指标：** 执行团队回报、优势符号冲突率、两读解释方差、门控/共享目标消融

**结果与负例：** Discovery大图6.91对MAPPO5.48；更开放野火306.6低于MAPPO315.3。大Discovery无共享目标7.71及全开门9.10反而高于完整方法。

**适用边界：** 单次初始化的留出世界测试不能代替跨训练种子置信区间；共享回归目标不能消除不可观测性或证明去混杂。门控非各任务最优，critic训练需1+n视图与实体注意力，执行无额外critic不等训练免费。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-27

**论文位置：** PDF 4, 5, 6, 7, 8。

## [2026-10] MPIL World Model

Bayesian Offline Multi-Agent Reinforcement Learning with Latent World Models

**作者：** Xi Xiong；Lu Liu；Yiming Li；Jakob Foerster

**论文：** [arXiv](https://arxiv.org/abs/2610.39576) · [PDF](https://arxiv.org/pdf/2610.39576)

**方法：** GRU潜状态重建观测；独立模型集成近似后验，累积离线子集细化模型；SAC集中训练/分散执行。

**实验协议：** 多智能体化D4RL三任务×四数据质量；5训练种子、每策略10测试episode；全局状态不进离线训练。

**数据与任务：** Hopper、HalfCheetah、Walker2d的局部观测D4RL变体。

**指标：** D4RL归一回报、联合预测JNRMSE、验证NLL变化/MPIL代理。

**结果与负例：** 12设置8项最佳；Hopper expert与Walker expert不如BC，HalfCheetah medium/full-replay不如MOMA-PPO；细化在Walker回放数据上收益较大。

**适用边界：** NLL差能追踪MPIL差，但未知真实熵使绝对MPIL不可直接算；小变化不保证模型准确；遗憾界需覆盖系数有界，N−1/2还假设后验收缩，参考归一性能差非真实最优遗憾。

**日期：** 2026-10（首次预印本年月）；首次预印本 2026-10-29

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-10] MoSDOT

Multi-Agent Coordination via Support-Preserving Distillation

**作者：** Sangmin Lee; Youngju Na; Chanmi Lee; Sung-eui Yoon

**论文：** [Paper](https://neurips.cc/virtual/2026/poster/152690) · [PDF](https://arxiv.org/pdf/2610.10087) · [Code](https://github.com/alex6095/mosdot)

**方法：** 将离线联合动作聚合成有限模式支持，以回放频率规定各模式容量，通过半离散最优传输划分噪声空间并训练流教师。局部学生以自身观测和噪声回归教师分量，联合价值引导动作提取；另设共享随机信号的执行版本，用共同模式选择刻画相关行动。

**实验协议：** Landmark诊断为4种子均值与1标准差；SMAC和MPE基准为6种子均值与2标准差。SMAC训练1000000梯度步，MPE为500000步，每50000步用10回合评价。共享随机信号与严格独立局部噪声分列，SDOT预处理计入总成本。

**数据与任务：** Landmark三主体模式诊断、XOR反相关动作诊断；SMACv1五地图的Good/Medium/Poor离线数据，SMACv2三地图Replay，以及MPE Simple Spread四种质量数据。离散任务采用identity支持，连续任务采用联合动作量化。

**指标：** Landmark教师的fan-free端点、route consistency、success和balance；局部跨噪声Jacobian比率及联合模式覆盖。基准报告任务回报，MPE另按随机和专家参照归一化；诊断端点、学生表现与任务回报保留各自统计对象。

**结果与条件：** Landmark教师fan-free和路由一致性为0.983、0.972，对照流匹配为0.857、0.856。SMACv1平均回报16.7对MAC-Flow 15.6，SMACv2为11.9对13.1，MPE为82.6对65.8。Landmark总耗时43.5分钟对38.9分钟，包含一次预处理。

**适用范围：** 教师路由和局部执行的信息范围分别定义；共享随机信号提供公共协调资源。基准强项随回放多模态和支持聚合变化，SMACv2平均低于所列直接对照。作者源码提供Landmark/XOR诊断接口。

**日期：** 2026-10 (首次预印本2026-10-07；正式NeurIPS 2026录用)；首次预印本 2026-10-07

**正文版本：** arXiv 2610.10087v3, 2026-11-04, 24 pages

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 19, 20

## [2026-11] Shapley / Banzhaf Machine

An Axiomatic Framework for Reinforcement Learning in Open Multi-Agent Systems

**作者：** Jianhong Wang；Yang Li；Samuel Kaski；Jonathan Lawry

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/148243) · [PDF](https://arxiv.org/pdf/2611.03301)

**方法：** 在POAM/IPPO上加入个体价值总和约束、其他成员值变化的奖励塑形、截断TD(λ)；以对称结构实现共享映射，另去除Efficiency得到Banzhaf变体。

**实验协议：** 开放团队NAHT，部分可控、其余来自五种预训练算法；五种子×128评估episode，未见惯例与未见算法类型分开；选各训练种子最佳checkpoint。

**数据与任务：** 改造MPE-PP、SMAC 5v6/3sv5z/8v9/10v11

**指标：** 团队回报、胜率、M−N配对分、未见惯例/类型、TD跨度敏感性

**结果与负例：** Efficiency多数任务有益，但10v11等例外；未见智能体类型上Banzhaf可与Shapley相当或更好。大任务受episode长截断时Banzhaf与原骨干等价。

**适用边界：** 奖励塑形/线性网络约束不等实测获得精确因果Shapley值；联盟—时间跨度映射是特定建模构造，不是通用信用可识别性。联盟数指数增长靠截断，最佳checkpoint评估不同最终checkpoint，置信区间受配对组成影响。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-02

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-11] Networked Average-Reward AC

Finite-Sample Convergence in Networked Average Reward MARL: Decentralization Pitfalls and Entropy Remedies

**作者：** Yizhou Zhang；Yashaswini Murthy；Laixi Shi；Adam Wierman

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/149372) · [PDF](https://arxiv.org/pdf/2611.04072)

**方法：** 局部softmax actor、k跳邻域线性差分critic、平均奖励双时间尺度更新；对固定状态分布加熵正则，给出带截断和特征误差底的有限样本分析。

**实验协议：** 局部弱耦合、空间指数衰减、统一混合/收缩、critic有界；全局正则结论还需策略概率下界和足够强固定状态熵。

**数据与任务：** 有限状态维护网络：路径8–64体、网格9–64体

**指标：** 梯度范数、正则值差、单边Nash gap、k/特征维度下每体greedy奖励

**结果与负例：** 直接product策略有次优局部极值；隐藏状态可使梯度0但单边gap>0。固定16维路径k1为.676±.002、k3降.392±.148，更多邻居并非必优。

**适用边界：** 强熵保证的是受限探索域内正则目标，不是原任务全局最优；局部表格规模随邻域增长，低维近似又有表达误差。数值图聚合四规模×三种子，区间是描述性而非每任务独立重复证据。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-02

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10。

## [2026-11] GWPO

Cooperative Multi-Agent Reinforcement Learning with Submodular Trajectory Rewards

**作者：** Yasaman Zolfimoselo；Nikolas Geroliminis；Maryam Kamgarpour

**论文：** [arXiv](https://arxiv.org/abs/2611.04774) · [PDF](https://arxiv.org/pdf/2611.04774)

**方法：** 定义窗口前曲率c_m；顺序固定前驱局部策略、采样其完整轨迹，当前智能体在自身m步历史扩展MDP求解边际收益。

**实验协议：** 已知独立转移/独立初态、可精确查询子集奖励；20×20交通监测网格H20、2–30体、10K共同初态评估，SubPO另五种子。

**数据与任务：** 模拟多UAV路网监测

**指标：** 次模总收益、相对GPO提升、运行秒、m与曲率、预算对齐回报差

**结果与负例：** 近似因子(1−c_m)/(2−c_m)并减估计误差，时间可加时回到1/2；20倍计算预算下SubPO在≤15体可比GWPO高至6%，30体仍较低。

**适用边界：** 固定m才多项式，状态规模含|S|^(m+1)；记忆增长成本不可忽略。不是未知动力学或碰撞耦合的保证；有限监测仿真不能外推一般连续控制。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-03

**论文位置：** PDF 3, 4, 5, 6, 7, 8。

## [2026-11] EFXPLORER

Cooperative Multi-Agent Reinforcement Learning via Epigraph-Form Guided Exploration

**作者：** Sungil Son；Hoseong Jung；Dahyun Oh；H. Jin Kim

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/153701) · [PDF](https://arxiv.org/pdf/2611.07066)

**方法：** 外循环从满足任务回报参照的rollout中选团队探索预算并平滑，内循环用外部优势与剩余内在收益的较紧项训练；智能体中心Successor Distance提供时序新颖性。

**实验协议：** MAPPO/IPPO两骨干，五种子±SD；MPE/SMAX30M步、VMAS9M步，同架构同环境比较；状态因子化和观测因子化分开。

**数据与任务：** MPE corridor/tag、SMAX、VMAS balance/give-way/transport/wheel

**指标：** 按任务线性归一团队回报、学习曲线、预算更新率/可行阈值/新颖性消融

**结果与负例：** 两骨干均改善图示回报；直接状态因子化优于联合状态和观测级因子化，固定零/最大预算较弱。

**适用边界：** 全支持非负真实优势是不退化的充分条件；采样PPO代理和有限rollout筛选并不实施该条件，不能声称每次更新都单调。还需训练状态分解、多个critic/距离网络，非无超参数或免费探索。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-04

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-11] s³

s$^3$: Simple Scaling of Swarms via Cooperative Multi-agent RL

**作者：** Kunal Jha；Gonçalo Faria；Shuyue Stella Li；Scott Geng；Faeze Brahman；Noah A. Smith；Yulia Tsvetkov；Max Kleiman-Weiner；Natasha Jaques

**论文：** [arXiv](https://arxiv.org/abs/2611.08615) · [PDF](https://arxiv.org/pdf/2611.08615)

**方法：** 共享策略、私有历史、选择性读写消息板；成功收益乘总token预算折扣，八支独立团队组归一，团队内生成token平均；探索任务用IcePop及score centering。

**实验协议：** Qwen3 .6B信息聚合/1.7B树探索，四体训练200更新，探索先SFT50更新；32留出题×六评估种子，扩到16体；每条件一个训练运行。

**数据与任务：** 私有整数排序；三叉树房间搜索

**指标：** 团队成功率、成功率/实际预算比例、消息数/广播送达数、重复房间率、规模迁移

**结果与负例：** 四体信息聚合93%，成功队伍在线SFT35%、个体奖励13%；探索六体较solo best-of-six高约7百分点，十六体信息聚合全部困难。

**适用边界：** 六评估种子不是六次独立训练；两合成任务和小模型范围有限。探索中的个体奖励与共享奖励无显著差异，四体对solo优势经校正不显著；广播一次调用可有N−1送达，token效率不是墙钟吞吐。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-05

**论文位置：** PDF 3, 4, 5, 6。

## [2026-11] SALT

A Separation Principle for Cooperative Multi-Agent Reinforcement Learning

**作者：** Lucia Pezzetti；Nicolas Lanzetti；Antonio Terpin；Florian Dörfler；Giorgia Ramponi

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/149847) · [PDF](https://arxiv.org/pdf/2611.09644)

**方法：** 共享目标条件价值/策略，训练首步按当前估计运输成本分配目标并全程固定，部署可每步重分配；底层可接Q/DDQN/PPO/A2C。

**实验协议：** 独立随机动力学、可加单体成本与OT终端代价；网格五训练种子×50评估，Manhattan八种子×500实例，20车训练转1–100车。

**数据与任务：** 随机网格；OpenStreetMap南Manhattan2087路口/4255有向路模拟

**指标：** 平均行程时间、到达率里程碑所需环境交互、未见群体规模迁移

**结果与负例：** Manhattan相对静态最短路中位时间改善14.8%–21.3%；网格SALT-PPO可达128体，MAPPO8体在2e9预算内未达70%里程碑。

**适用边界：** 随机情形分离一般为成本上界，确定性才精确；不涵盖强碰撞/拥堵耦合或任意团队奖励。匈牙利指派仍O(N³)，学习不依赖群体规模不等系统计算不增长；城市实验只比静态启发式。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-06

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9, 10。

## [2026-11] LEICA

Addressing Exogenous Variability in Cooperative Multi-Agent Reinforcement Learning

**作者：** Seongmin Kim；Woohyeon Byeon；Jiwon Jeon；Seungyul Han；Youngchul Sung

**论文：** [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/149019) · [PDF](https://arxiv.org/pdf/2611.22067)

**方法：** 前10%训练估计状态分区，局部历史编码context；响应预测器Jacobian与价值梯度混合生成坐标权重，中心化直接变化反事实代理塑形MAPPO奖励。

**实验协议：** 训练10M步，五SMAX任务×八种子，均值±SEM；63对手策略结合距离共189配置，按已见/留出机制分开；对手参数在episode内固定。

**数据与任务：** SMAX五图；补充MABrax物理参数扰动

**指标：** 已见/未见机制胜率、回报、分区扰动敏感性、训练/部署成本

**结果与负例：** 总体未见胜率59.5±3.2，对MAPPO34.5±3.0；大规模自动分区33.9±4.6低于人工45.9±5.1，分区错误会明显损害迁移。

**适用边界：** 敏感度是学得模型的局部延迟影响代理，未条件化其他成员实际动作，不等无混杂因果效应。外生机制固定与同时学习对手不同；一步边际独立不足以推出联合因子化，文中另有该假设。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-17

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 9。

## [2026-11] DisQ

Testing for Coordination Failures in Cooperative Multi-Agent Reinforcement Learning

**作者：** Dennis Gross；Jørn Eirik Betten；Helge Spieker

**论文：** [arXiv](https://arxiv.org/abs/2611.27368) · [PDF](https://arxiv.org/pdf/2611.27368)

**方法：** 对每对智能体Qmax绝对差求和，以校准分位阈值决定是否执行候选episode；可接随机或遗传初态生成器。

**实验协议：** 共享或独立DQN，两种训练口径；每测试方法1000候选预算×25次重复，失败主比较用验证回报低分位阈值；Q分歧校准成本另计。

**数据与任务：** Simple Spread2–6体、Speaker Listener、Coin Collector、Knight Wizard Zombies

**指标：** 低阈值失败率、失败总数/实际执行数、测试回报、运行级效应量与检验、筛选率

**结果与负例：** 独立Speaker Listener遗传DisQ1008/4444失败，对随机1250/25000；筛选率提高不等总失败数增加。共享Spread三体随机DisQ失败率.034低于随机.050，是反例。

**适用边界：** Q差需要值尺度可比且暴露Q接口，不适用任意策略；只看初态会漏后期失配。低回报定义不能单独归因协调失败；正文Comments写STVR但未核正式录用，按预印本状态。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-20

**论文位置：** PDF 6, 7, 8, 9, 15, 16, 17。

## [2026-11] Contract Shielding

Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning

**作者：** Omar Adalat；Edwin Hamel-De le Court；Francesco Belardinelli

**论文：** [arXiv](https://arxiv.org/abs/2612.00538) · [PDF](https://arxiv.org/pdf/2612.00538)

**方法：** 有限历史/环境抽象与安全LTL自动机，检查局部掩码笛卡尔积的所有联合后继；首轮公开广播选择整episode合同，跟踪严格共享token预算。

**实验协议：** 七个符号控制基准，五独立种子、每设置名义1M步；预算1–16符号，Forklift扩至10体；训练时长不含离线合同构建。

**数据与任务：** Airlock/Bridge/Coverage/Daycare/Forklift/Junction/Rescue

**指标：** 团队回报、全训练违规数、最坏通信量、合同合成时间与规模

**结果与负例：** Airlock Contract-IPPO回报6.953、0违规，factorised6.053、0违规；10体Forklift9.397对factorised.380，均0违规。

**适用边界：** 保证依赖可靠公开通信、保守涵盖所有支持后继的正确抽象与兼容策略；最少通信仅在给定有限表/抽象内，最优安全回报保留还有额外可表达条件。联合认证可能指数增长，非任意连续未知系统的安全RL保证。

**日期：** 2026-11（首次预印本年月）；首次预印本 2026-11-30

**论文位置：** PDF 3, 4, 5, 6, 7, 8, 17, 22, 24。

## [2026-12] LION

Learning over Imagined Observations for N-Agent Ad Hoc Teamwork

**作者：** Felipe Procaci Kestelman；Mateus Levi Simões Fernandes；Alberto Sardinha

**论文：** [arXiv](https://arxiv.org/abs/2612.03884) · [PDF](https://arxiv.org/pdf/2612.03884)

**方法：** MARIE式观测Tokenizer、Transformer与Perceiver仅汇合可控成员；按子团队人数/槽位分批，短想象轨迹更新PPO。

**实验协议：** 仅SMAC 3s_vs_5z；5训练运行、每次128评估；每100真实步约45000想象步；未见伙伴评估用不同训练seed的同五类策略。

**数据与任务：** SMAC 3s_vs_5z；IPPO/MAPPO/QMIX/VDN/IQL伙伴池。

**指标：** 实际环境步、匹配回报阈值交互量、域外伙伴回报及伙伴类型probe。

**结果与负例：** 400k步回报约18.3；达到POAM最终回报80%用221k对11.57M步；主要由伤害等塑形回报构成，双方胜局仍少。

**适用边界：** 未控制计算与梯度次数，LION随机动作评估而POAM贪心；只测一图，probe潜变量未显示优于原观察的伙伴信息。

**日期：** 2026-12（首次预印本年月）；首次预印本 2026-12-02

**论文位置：** PDF 3, 4, 5, 6, 7。

## [2026-12] AHT-HD

Ad-Hoc Teamwork from Human Demonstrations

**作者：** Darius Muglich; Niklas Lauffer; Tin Dizdarević; Jakob Nicolaus Foerster

**论文：** [Paper](https://neurips.cc/virtual/2026/poster/148597) · [PDF](https://arxiv.org/pdf/2612.08646v1) · [Code](https://github.com/bold-lab-ai/aht-hd)

**方法：** 掩码策略VAE从座位局部观测序列编码潜变量，以原始行动训练LSTM解码器；集合搜索联合奖励自博弈能力与跨惯例区分度，再用带参考KL约束的PPO重建可交互代理。参考质量到请求KL半径的经验校准使用模拟器rollout，训练策略与评测伙伴分开构建。

**实验协议：** 评测使用3个潜在代理与2个BC代理，在1024场共享游戏上比较固定检查点，表中误差为逐游戏套件均值的标准误。合规被测策略仅用2000局人类训练游戏，潜在训练伙伴数为4；评测代理使用完整私有人类语料。第二次构建重训编码器并重做搜索，沿用语料与PPO重建种子。

**数据与任务：** 双人Hanabi与AH2AC2；区分合规训练语料、完整私有语料、留出评测代理与独立人类审计集。覆盖诊断使用19维固定行为统计，潜变量维度为32；训练、校准、评测与审计数据来源分别记录。

**指标：** 自博弈SP、交叉配合XP、分伙伴族回报、逐游戏配对bootstrap、Holm校正、行为密度反向KL与低覆盖尾部补充率。固定检查点的游戏不确定性与编码器/伙伴族构建重复分别统计。

**结果与条件：** 潜在代理平均SP为21.24、XP为11.93；BC代理对应23.82与23.78。原始行为空间的人类到套件KL为BC 4.13、潜在3.21、联合2.88；在BC密度最低的10%人类点中，潜在套件为87.2%的点提供更高密度。第二次构建的尾部补充率为95.5%。

**适用范围：** 结果主要对应Hanabi代理评测与固定行为表示。完整私有语料用于构建留出伙伴，和被测方法的合规训练预算分列；模拟器校准成本单列。代理族敏感性、直接真人配合表现与人类惯例频率属于不同评价对象。

**日期：** 2026-12 (arXiv首版2026-12；NeurIPS 2026接收信息公开于2026-09)；首次预印本 2026-12-05

**正文版本：** arXiv 2612.08646v1, 2026-12-05

**论文位置：** PDF 4, 5, 6, 7, 8, 9, 17, 19, 20, 23, 24, 25, 38, 39, 43, 46, 47

## [2026-12] QUEST

QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams

**作者：** Arsh Verma; Tejus Gupta; Jeff Schneider

**论文：** [Paper](https://neurips.cc/virtual/2026/poster/148917) · [PDF](https://arxiv.org/pdf/2612.04948v1)

**方法：** 同类型机器人共享Q网络与经验池，以局部图注意力编码后验、剩余预算、伙伴位置及未完成路线。每段可变时长路线完成后形成转移；奖励累计真实信息收益、行驶成本与完成奖励，采用每决策一次折扣的双Q目标。异质团队共享骨干并使用类型输入与Q头。

**实验协议：** QUEST只在maze、目标密度0.1与正负30%随机预算上训练，BC在Gascola上训练；评价密度0.03。单地面机器人与同质团队各3训练种子，异质策略1次训练。主要团队表每规模1000回合，规划器和压力测试用首个50回合块；异质每组成25回合。误差条主要为回合标准误。

**数据与任务：** maze、tunnels、asterisk、open-asterisk及Gascola场地几何；目标、传感与运动均为仿真。地面团队包含2至4机器人；异质训练为地面与空中数量各1或2，测试扩至各1至4。通信中断延迟共享并在重连后合并后验，失效测试让机器人永久停止。

**指标：** F-score随团队路径长度的曲线、固定预算检查点、重复覆盖、总路径与区域重入。共享后验更新、可行动作及掩码保持一致；伙伴输入移除与从单机器人训练的策略部署分别构成对照。训练种子、测试回合与固定回合块分别计数。

**结果与条件：** 4地面机器人在1000回合上的F-score为0.910，对照BC-PathEIG为0.875。相同策略与回合中清空claim map，在首个50回合块的检查点损失0.039至0.060。异质1空中加2至4地面、共75回合，在路径长度500时为0.759对0.728，总路径734对818；完整预算后BC在16种组成中的14种达到更高最终F-score。

**适用范围：** 收益集中于受限地形、团队拥挤与预算仍紧的阶段。异质结果来自单次训练；Gascola仅转移场地几何。每决策折扣、按路线计奖励及预算耗尽时继续bootstrap共同定义学习目标；通信条件包含后验、位置与路线共享，claim map提供意图而保持软协调。

**日期：** 2026-12 (首次arXiv预印本2026-12；正式出处NeurIPS 2026)；首次预印本 2026-12-03

**正文版本：** arXiv 2612.04948v1, 2026-12-03

**论文位置：** PDF 1, 3, 4, 5, 6, 7, 8, 9, 10, 14, 15, 17, 18, 19, 24
