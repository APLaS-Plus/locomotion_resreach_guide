# locomotion_resreach_guide

## 一、基础原理入门

**OpenAI Spinning Up in Deep RL**：面向连续控制与策略梯度家族的经典零基础强化学习入门文档与代码教程。

- 文档：[https://spinningup.openai.com/en/latest/](https://spinningup.openai.com/en/latest/)
- 代码：[https://github.com/openai/spinningup](https://github.com/openai/spinningup)

**PPO & Legged Gym / RSL-RL**：确立了截断策略梯度算法、GPU 千环境并行仿真与最早足式真机迁移标准范式，配套目前运控界最主流的rsl_rlPPO 工程示范。

- PPO 论文：[https://arxiv.org/abs/1707.06347](https://arxiv.org/abs/1707.06347)
- RSL-RL PPO 实现：[https://github.com/leggedrobotics/rsl\_rl/blob/main/rsl\_rl/algorithms/ppo.py](https://github.com/leggedrobotics/rsl_rl/blob/main/rsl_rl/algorithms/ppo.py)
- rsl_rl 算法库：[https://github.com/leggedrobotics/rsl\_rl](https://github.com/leggedrobotics/rsl_rl)
- rsl_rl 系统论文：[https://arxiv.org/abs/2509.10771](https://arxiv.org/abs/2509.10771)
- Legged Gym 论文：[https://arxiv.org/abs/2109.11978](https://arxiv.org/abs/2109.11978)
- legged_gym 代码：[https://github.com/leggedrobotics/legged\_gym](https://github.com/leggedrobotics/legged_gym)

### 最常用仿真训练用引擎

**Isaac Gym**：基于 GPU 端到端并行仿真的经典足式训练底座，代码扁平易拆解，适合零基础跑通首个训练与部署流程。

- 论文：[https://arxiv.org/abs/2108.10470](https://arxiv.org/abs/2108.10470)
- unitree_rl_gym：[https://github.com/unitreerobotics/unitree\_rl\_gym](https://github.com/unitreerobotics/unitree_rl_gym)
- legged_gym：[https://github.com/leggedrobotics/legged\_gym](https://github.com/leggedrobotics/legged_gym)

**Isaac Lab**：NVIDIA 当前主力维护的新一代多模态 GPU 机器人学习仿真框架，学术界与工业界正在全面迁移至此。

- 论文：[https://arxiv.org/abs/2511.04831](https://arxiv.org/abs/2511.04831)
- 官方仓库：[https://github.com/isaac-sim/IsaacLab](https://github.com/isaac-sim/IsaacLab)
- 足式扩展（robot_lab）：[https://github.com/fan-ziqi/robot\_lab](https://github.com/fan-ziqi/robot_lab)

**MuJoCo & MuJoCo Playground**：高精度物理接触求解器，既是跨引擎 Sim2Sim 验证的金标准，也通过 Playground 提供了新兴的 GPU 并行训练能力。

- MuJoCo 引擎：[https://github.com/google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)
- MuJoCo Playground：[https://github.com/google-deepmind/mujoco\_playground](https://github.com/google-deepmind/mujoco_playground)
- Playground 论文：[https://arxiv.org/abs/2502.08844](https://arxiv.org/abs/2502.08844)

## 二、泛用性的模型训练方法发展历史

**RMA (Rapid Motor Adaptation)**：两阶段特权蒸馏代表作，先用特权环境参数训练基础策略与环境编码器，再冻结策略并用本体历史观测去拟合特权隐空间。

- 论文：[https://arxiv.org/abs/2107.04034](https://arxiv.org/abs/2107.04034)
- 项目页：[https://ashish-kmr.github.io/rma-legged-robots/](https://ashish-kmr.github.io/rma-legged-robots/)
- Extreme Parkour 衍生：[https://github.com/chengxuxin/extreme-parkour](https://github.com/chengxuxin/extreme-parkour)
- rl_locomotion 参考：[https://github.com/antonilo/rl\_locomotion](https://github.com/antonilo/rl_locomotion)

**DreamWaQ**：单阶段非对称 Actor-Critic 架构，通过β-VAE 联合估计显式机身速度并重构下一帧观测，以隐式想象地形特征取代繁琐的两阶段蒸馏。

- 论文：[https://arxiv.org/abs/2301.10602](https://arxiv.org/abs/2301.10602)
- 社区复现（Manaro-Alpha）：[https://github.com/Manaro-Alpha/DreamWaQ](https://github.com/Manaro-Alpha/DreamWaQ)
- 社区复现（go2_dreamwaq）：[https://github.com/curieuxjy/go2\_dreamwaq](https://github.com/curieuxjy/go2_dreamwaq)

**HIMLoco**：单阶段类 JEPA 对比学习方法，放弃对含噪原始观测的解码重构，直接在隐空间对齐预测响应与下一帧状态编码以提升收敛速度与抗扰性。

- 论文：[https://arxiv.org/abs/2312.11460](https://arxiv.org/abs/2312.11460)
- 项目页：[https://junfenglong.com/HIMLoco/](https://junfenglong.com/HIMLoco/)
- 官方代码：[https://github.com/InternRobotics/HIMLoco](https://github.com/InternRobotics/HIMLoco)

## 三、减少奖励函数调参的重要方法

**AMP & AMP for Hardware**：引入对抗判别器区分参考动捕与策略的状态转移并输出风格奖励，大幅减少手工步态塑形奖励调参并实现自然步态切换。

- 原论文：[https://arxiv.org/abs/2104.02180](https://arxiv.org/abs/2104.02180)
- 真机论文：[https://arxiv.org/abs/2203.15103](https://arxiv.org/abs/2203.15103)
- 官方代码：[https://github.com/Alescontrela/AMP\_for\_hardware](https://github.com/Alescontrela/AMP_for_hardware)

## 四、最前沿工作方向

### 借由世界模型训练策略

**RWM & RWM-U**：训练自回归神经动力学世界模型作为代理仿真器，并在其想象轨迹中结合不确定性惩罚进行基于模型的策略优化。

- RWM 论文：[https://arxiv.org/abs/2501.10100](https://arxiv.org/abs/2501.10100)
- RWM-U 论文：[https://arxiv.org/abs/2504.16680](https://arxiv.org/abs/2504.16680)
- 官方代码：[https://github.com/leggedrobotics/robotic\_world\_model](https://github.com/leggedrobotics/robotic_world_model)
- 轻量版：[https://github.com/leggedrobotics/robotic\_world\_model\_lite](https://github.com/leggedrobotics/robotic_world_model_lite)
- 算法库：[https://github.com/leggedrobotics/rsl\_rl\_rwm](https://github.com/leggedrobotics/rsl_rl_rwm)

**SuperMimic**：学习单一可微分世界模型并反传解析梯度，高效驱动人形机器人全身运动控制策略训练。

- 论文：[https://arxiv.org/abs/2610.28480](https://arxiv.org/abs/2610.28480)
- 官方代码：[https://github.com/HybridRobotics/supermimic](https://github.com/HybridRobotics/supermimic)

### 借由可微仿真引擎训练策略

**NablaEngine**：面向人形机器人（如 Unitree G1）设计的融合核 GPU 可微分物理引擎，提供高精度解析梯度与 PyTorch/JAX 接口。

- 代码：[https://github.com/sailab-ai/NablaEngine](https://github.com/sailab-ai/NablaEngine)

**∇PO (NablaPO) & ∇Mimic (NablaMimic)**：与 NablaEngine 配套的一阶解析梯度策略优化算法与全身动作追踪框架，利用仿真器精确梯度实现分钟级高效策略训练。

- 论文：[https://arxiv.org/abs/2610.41654](https://arxiv.org/abs/2610.41654)
- NablaPO 代码：[https://github.com/sailab-ai/NablaPO](https://github.com/sailab-ai/NablaPO)
- NablaMimic 代码：[https://github.com/sailab-ai/NablaMimic](https://github.com/sailab-ai/NablaMimic)
