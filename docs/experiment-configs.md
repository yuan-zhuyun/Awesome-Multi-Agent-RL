# 实验配置与预算

[论文目录](../README.md) · [作者实现导航](code-map.md)

把论文实验设置、仓库配置模板和启动时的覆盖值对应起来，可以明确每次比较使用的模型、数据、角色更新与计算预算。以下代码链接固定到具体commit，论文设置沿各篇详解中的正文版本。

## Contents

- [HILA：参数覆盖与两阶段训练](#hila参数覆盖与两阶段训练)
- [MAE：角色分组与批量定义](#mae角色分组与批量定义)
- [MoSDOT：诊断任务与基准预算](#mosdot诊断任务与基准预算)
- [ALEM：环境步、主体样本与种子](#alem环境步主体样本与种子)
- [对照实验的配置记录](#对照实验的配置记录)

## HILA：参数覆盖与两阶段训练

[HILA](https://arxiv.org/abs/2603.07972)的元策略在EVAL、CREATE、DEFER间选择，内层训练求助决策，外层用专家轨迹做SFT。[统一训练入口](https://github.com/USC-Melady/HILA/blob/28e5e54340d277c7bbe04ce46581351b2d1ec282/src/train.py)将命令行字段传入GRPO/SFT配置；学习率与梯度累积可以沿下面三层追踪。

| 配置位置 | 学习率 | 梯度累积 | 训练轮数 |
| --- | --- | --- | --- |
| [GRPOConfig类默认](https://github.com/USC-Melady/HILA/blob/28e5e54340d277c7bbe04ce46581351b2d1ec282/src/trainer/grpo_config.py) | 1e-4 | 8 | 1 |
| [训练入口的命令行默认](https://github.com/USC-Melady/HILA/blob/28e5e54340d277c7bbe04ce46581351b2d1ec282/src/train.py) | 2e-4 | 8 | 1 |
| [GRPO启动脚本的显式值](https://github.com/USC-Melady/HILA/blob/28e5e54340d277c7bbe04ce46581351b2d1ec282/scripts/run_train_grpo_mode.sh) | 5e-5 | 32 | 2 |

GRPO入口的完成长度为32；SFT入口默认1024，[SFT启动脚本](https://github.com/USC-Melady/HILA/blob/28e5e54340d277c7bbe04ce46581351b2d1ec282/scripts/run_train_sft_mode.sh)显式使用768。[配置构造](https://github.com/USC-Melady/HILA/blob/28e5e54340d277c7bbe04ce46581351b2d1ec282/src/train.py)中的clip_eps传值行处于注释状态，[GRPOConfig](https://github.com/USC-Melady/HILA/blob/28e5e54340d277c7bbe04ce46581351b2d1ec282/src/trainer/grpo_config.py)保留0.2；记录最终配置可以把参数解析、传递与训练使用逐层对应。求助专家、底座版本、离线候选组和适配器来源一起决定实验输入。

固定底座、候选组、专家质量和最终优化参数，分别改变配置覆盖位置与GRPO/SFT训练日程，再同时记录准确率、DEFER比例、专家调用及token成本，可以研究配置接口与反馈积累怎样影响后续能力。论文的3主体、3轮与LoRA秩16作为实验设置单独保存。

## MAE：角色分组与批量定义

[MAE](https://aclanthology.org/2026.emnlp-main.1734/)由共享模型承担Proposer、Solver和Judge。正式论文中的300步、batch 64与难度估计5次采样，分别对应训练日程、批量口径与课程反馈。当前[通用YAML模板](https://github.com/ulab-uiuc/Multi-agent-evolve/blob/d71c00bd4cce560e38730fd8be1300253a4be0cc/absolute_zero_reasoner/configs/azr_ppo_trainer_general.yaml)和[MAE启动脚本](https://github.com/ulab-uiuc/Multi-agent-evolve/blob/d71c00bd4cce560e38730fd8be1300253a4be0cc/scripts/selfplay/mae.sh)提供了另外两层可核对设置。

| 字段 | 通用模板 | MAE启动脚本 |
| --- | --- | --- |
| data.train_batch_size | 128 | 128 |
| 难度估计n_samples | 3 | 5 |
| trainer.total_training_steps | 1000 | 继承模板，可由末尾参数覆盖 |
| 模型入口 | deepseek-llm-7b-chat | Qwen2.5-3B-Instruct |
| include_references | false | 0.5 |
| actor.ppo_mini_batch_size | 256 | 脚本声明64，随后由入口重算 |

[训练入口](https://github.com/ulab-uiuc/Multi-agent-evolve/blob/d71c00bd4cce560e38730fd8be1300253a4be0cc/absolute_zero_reasoner/main_azr_ppo.py)按 `train_batch_size × problem_types数量 × (train_propose为真时取2，否则取1)` 重设actor mini-batch。上述脚本使用1类任务、train_propose=True，因此该赋值处为 `128 × 1 × 2 = 256`；同时data_len由batch与update_iteration相乘，在当前值下为128。角色样本构成、配置字段和最终优化批量因而需要共同记录。

以同一初始题目池和生成预算比较参考比例、质量筛选与角色冻结时，保存合并后的配置、入口重算值、实际训练步数和各角色样本数。内部Judge反馈与外部测试裁判分别评价；论文测试中的Nemotron-70B和训练Judge的可见信息沿原评价协议保留。

## MoSDOT：诊断任务与基准预算

[MoSDOT](https://arxiv.org/abs/2610.10087)的[作者项目目录](https://github.com/alex6095/mosdot/blob/64df12bb43ee53f4cec8e10ed8aab7fa6bced693/README.md)将Landmark对应到Fig.3、Tables 7–8，将XOR对应到Fig.5。[Landmark说明](https://github.com/alex6095/mosdot/blob/64df12bb43ee53f4cec8e10ed8aab7fa6bced693/landmark/README.md)列出4种教师、4个种子和每次40000训练步；teacher、SDOT与预计算入口分别组织目标生成、传输匹配和缓存。

| 实验对象 | 训练或计算预算 | 统计与评价对象 |
| --- | --- | --- |
| Landmark路径诊断 | 当前说明每次40000步 | 4种方法、4个种子；端点、路径与模式覆盖 |
| 论文SMAC基准 | 1000000梯度步 | 6个种子，2倍标准差 |
| 论文MPE基准 | 500000梯度步 | 6个种子，2倍标准差 |
| 论文诊断汇总 | 对应诊断设置 | 4个种子，1倍标准差 |

固定回放、教师与学生容量，分别计入[SDOT预计算](https://github.com/alex6095/mosdot/blob/64df12bb43ee53f4cec8e10ed8aab7fa6bced693/landmark/methods/mosdot/precompute_sdot.py)、训练和执行耗时，可以把路由质量与计算资源联系起来。XOR中的共享随机信号作为执行信息记录；围绕信号时延、同步和维数展开配对实验，能定位联合模式保持对公共信息的依赖。

## ALEM：环境步、主体样本与种子

[ALEM](https://arxiv.org/abs/2606.08340)把基础进展和协作成就分开计分。当前[MAPPO配置](https://github.com/alem-world/alem-env/blob/33d8a8bbe2f577bb6ad020687c6b2fb9c8e5d0db/baselines/config/mappo_rnn.yaml)采用symbolic环境、Easy训练条件、动作掩码、独立奖励与0个额外通信通道；[MAPPO源码](https://github.com/alem-world/alem-env/blob/33d8a8bbe2f577bb6ad020687c6b2fb9c8e5d0db/baselines/mappo_rnn.py)连接该配置、集中式critic、训练和最终评价。

| 字段 | 固定版本配置值 |
| --- | --- |
| TOTAL_TIMESTEPS | 1000000000 |
| NUM_ENVS / NUM_STEPS | 512 / 64 |
| NUM_SEEDS / SEED | 1 / 0 |
| TEST_NUM_EPISODES / TEST_MAX_STEPS | 20 / 10000 |
| EVAL_DIFFICULTIES | easy |

该训练入口按 `TOTAL_TIMESTEPS // NUM_STEPS // NUM_ENVS` 计算更新轮数，以上值对应30517轮。一次rollout包含 `512 × 64 = 32768` 个环境转移；在3主体实例下，对应 `3 × 512 × 64 = 98304` 个主体动作样本。环境转移、主体样本和优化更新作为三种预算分别统计。

[语言主体配置](https://github.com/alem-world/alem-env/blob/33d8a8bbe2f577bb6ad020687c6b2fb9c8e5d0db/baselines/llm/config/config.yaml)默认3主体、20个评价episode、4个并发worker，提供通信与scratchpad设置。并发worker、环境评价种子和独立训练种子对应不同统计单位。论文开放/闭源模型的20/10个环境种子、PPO/PQN扫参5/3个训练种子和100000000/1000000000环境步预算，沿各实验行分别保留。固定世界、规则披露与动作接口，再改变通信和记忆，有助于将协作收益对应到具体资源。

## 对照实验的配置记录

| 记录项 | 对应的比较对象 |
| --- | --- |
| 论文正文版本、源码commit、环境和模型版本 | 科学设置与实现版本 |
| 配置类、模板、命令行、启动脚本及运行时重写 | 最终使用的超参数 |
| 初始数据、角色样本、回放或环境转移 | 学习信息与交互预算 |
| 训练种子、评价世界、伙伴及专家 | 重复单位与可用信息 |
| 预处理、训练、推理、通信和专家调用 | 完整成本与执行条件 |
