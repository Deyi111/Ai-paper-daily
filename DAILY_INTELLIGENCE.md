# 🤖 Embodied AI & Robotics Frontier Briefing (2026-12-14)

> *Automated Intelligence Briefing generated via custom ETL scoring pipeline. Prioritizes foundation models, manipulation, locomotion, and physical AI systems.*

---

### Top 1: Reinforcement Learning of Reduced-Order Models for Frontal-Plane Stability of Bipedal Systems
- **Priority Score**: `140 pts` | **Published**: `2026-12-11`
- **Focus Tracks**: `#bipedal` `#reinforcement learning` `#locomotion`
- **Key Authors**: Harsha Karunanayaka, Mohammad H. Mahoor, Matt H. Gordon
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.18815v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.18815v1)

**Executive Abstract**:
> Achieving stable bipedal locomotion in the frontal plane at low stride frequencies remains challenging, particularly as the complexity of the model increases. We introduce a reinforcement learning (RL) framework for shaping swing leg length trajectories in actuated spring loaded inverted pendulum (ASLIP) models without reference gaits, while lateral foot placement remains governed by a Raibert style controller. At the evaluated stride duration of T = 0.5 s, the learned policies achieved fall free locomotion in all model configurations and reduced the impact forces associated with leg mass. The fixed hip model also exhibited a characteristic double hump ground reaction force profile consistent with human walking. Despite being trained without external disturbances, the learned policies exhibited inherent robustness to lateral perturbations, particularly for the actuated hip model with a lumped shank mass. Finally, a comparison with fixed trajectories optimized using the Covariance Matrix Adaptation Evolution Strategy (CMA-ES) showed that RL achieved a higher mean reward per step for the actuated hip models, while CMA-ES did not find a stable solution for the fixed hip model. These results highlight the benefit of state dependent trajectory adaptation over fixed trajectory optimization.

---

### Top 2: Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- **Priority Score**: `140 pts` | **Published**: `2026-12-11`
- **Focus Tracks**: `#humanoid` `#vision-language-action`
- **Key Authors**: Thinker Team, Peng Gao, Jichao Jiao et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.18668v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.18668v1)

**Executive Abstract**:
> Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

---

### Top 3: PLAMI: Efficient Robot Agents for Long-Horizon Manipulation
- **Priority Score**: `135 pts` | **Published**: `2026-12-11`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Sara Pieri, Paul Pacaud, Josef Sivic et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.19034v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.19034v1)

**Executive Abstract**:
> Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy. It delegates subtasks to the policy and constructs structured execution reports and compact visual summaries to assess progress and diagnose failures. When execution fails, the agent decides whether to retry the policy or make targeted corrections through direct control. This enables our approach to exploit efficient learned motor skills while selectively engaging more costly agent-driven manipulation. All decisions rely solely on robot-accessible information, without privileged environment state or task success signals. We evaluate PLAMI on RoboCasa365, RoboVoLo, and a real UR5 robot. Our approach achieves state-of-the-art performance, with particularly strong gains on long-horizon tasks. On RoboCasa365, PLAMI improves task success by 16.7 points while reducing inference cost by a factor of 3.6 compared with an agent using basic observation and control tools. Extensive ablations demonstrate the benefits of execution feedback for monitoring and selective intervention.

---

### Top 4: Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation
- **Priority Score**: `95 pts` | **Published**: `2026-12-11`
- **Focus Tracks**: `#vision-language-action`
- **Key Authors**: Juncheng Mu, Chengyu Bai, Longfei Li et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.19032v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.19032v1)

**Executive Abstract**:
> Powerful general-purpose video foundation models offer a promising source of transferable manipulation knowledge beyond costly robot demonstrations. Yet visual instruction following does not directly translate into effective closed-loop robot control. We introduce Visual Thought Action (VTA), an agentic framework that grounds pretrained video priors in robot manipulation through visual thought, a dense spatiotemporal representation capturing both what to accomplish and how to accomplish it. VTA organizes manipulation into agent-defined semantic subtasks, each imagined as a coherent visual event, preserving the native joint generation paradigm of pretrained video models. An inverse dynamics model compiles each visual plan into compact, action-grounded memory, which a vision-language-action expert reuses for high-frequency feedback control. This design decouples the semantic horizon of visual planning from the frequency of physical execution. With only approximately 20 hours of target-embodiment adaptation data, the MiniMax H3 video expert achieves 88.13% visual instruction following on RoboDojo-Open. VTA achieves 83.8% success on RoboTwin Clean2Random and 81% across five unseen real-world tasks without task-specific fine-tuning. Compared with GPT-6 Astra direct control, VTA achieves comparable success (81% vs. 84%) with an approximately 36x speedup, reducing average task completion time from approximately 15 minutes to 25 seconds. Beyond execution, visual thought serves as a reusable interface for multimodal in-context learning, dense reward guidance, and synthetic demonstration generation. These results suggest that broad manipulation knowledge can be acquired through large-scale video pretraining and grounded in efficient robot control with limited embodiment-specific data.

---

### Top 5: PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints
- **Priority Score**: `95 pts` | **Published**: `2026-12-11`
- **Focus Tracks**: `#humanoid`
- **Key Authors**: Seokju Lee, Jeongtae Lee, Jeonghyeok Lim et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.18951v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.18951v1)

**Executive Abstract**:
> Estimating a humanoid robot's orientation, velocity, and position from proprioceptive measurements remains challenging due to accumulated inertial errors and changing contact conditions. Existing learning-based estimators generally require recorded motion data for training, even without ground-truth state supervision. To eliminate this dependency, we propose PINE (Physics-Informed Neural Estimation), a humanoid state estimation framework trained from physical constraints without motion trajectories. PINE generates independent collocation points from a robot model and learns state corrections by enforcing IMU kinematic consistency and physical contact constraints. During inference, PINE combines analytical IMU propagation with learned corrections to recursively estimate the robot's orientation, velocity, and position using only IMU and joint sensor measurements. On 26 real-world Unitree G1 recordings, PINE achieves a mean absolute trajectory error of 1.09 m and a rotation error of 3.6$^\circ$, reducing trajectory error by 49\% compared with the best-performing prior method. On three unseen simulation tasks, PINE achieves mean position and velocity errors of 0.083 m and 0.056 m/s, respectively, outperforming the evaluated baselines on both metrics. These results show that physics-informed learning can achieve accurate humanoid state estimation across diverse motions without recorded motion trajectories.

---

