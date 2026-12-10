# 🤖 Embodied AI & Robotics Frontier Briefing (2026-12-10)

> *Automated Intelligence Briefing generated via custom ETL scoring pipeline. Prioritizes foundation models, manipulation, locomotion, and physical AI systems.*

---

### Top 1: Efficient Real-World RL Post-Training in OOD Environments
- **Priority Score**: `165 pts` | **Published**: `2026-12-09`
- **Focus Tracks**: `#reinforcement learning` `#vision-language-action` `#vla`
- **Key Authors**: Fan Yang, Ziqian Wang, Jialan Wu et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.15351v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.15351v1)

**Executive Abstract**:
> Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks. Real-world reinforcement learning (RL) is widely used to adapt such policies, but when the SFT policy rarely succeeds in the target environment, existing real-world RL methods become inefficient and can fail to improve the policy. We study real-world RL in such out-of-distribution (OOD) target environments. Unlike most real-world RL methods, we collect no additional demonstrations in the OOD target environment, and instead reuse the demonstrations already collected for SFT. Our key insight is that the dynamics and the task progress captured by the demonstrations transfer to the OOD target environment even when the demonstrated actions do not. We propose DEPO, Dynamics-guided Exploration and Policy Optimization, which pretrains a dynamics model and a value function from the demonstrations, and uses both models to steer the exploration of the policy and to provide model-based gradients for optimizing flow-matching policies. On two contact-rich real-world tasks where the SFT policy has a near-zero success rate, DEPO reaches a success rate of 96.7% within 75 minutes of wall-clock training time and 73.3% within 54 minutes, while the strongest baseline reaches 56.7% and 13.3% with the same number of training episodes. Project page: https://um-arm-lab.github.io/DEPO/

---

### Top 2: Steer-S1: Scaling World-Action Models via Steerability Pretraining
- **Priority Score**: `135 pts` | **Published**: `2026-12-09`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Hanyang Yu, Haitao Lin, Qijin She et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.15277v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.15277v1)

**Executive Abstract**:
> Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to novel tasks. We introduce Steer-S1, a steerable WAM that combines these strengths by using an external VLM to specify what to do, which object to interact with, and how to move. Steer-S1 translates this guidance into precise actions while retaining the efficiency of learned action priors. We enable this capability through Steerability Pretraining on our 6,500-hour SteerData corpus, which aligns heterogeneous robot demonstrations with subtask instructions, target boxes, and 2D end-effector trajectories. We further propose Guidance Progress Modeling (GPM), which jointly predicts actions and future visual states to capture scene dynamics and progress toward the guided objective. As pretraining data scales, downstream success rises by 55 percentage points with our approach versus 11 points with standard WAM pretraining. In simulation, Steer-S1 achieves 80.1% overall success on RoboTwin 2.0 (+13.8 points in randomized scenes via VLM guidance) and leads on RoboDojo while using over 96% fewer VLM tokens and up to $22\times$ less wall-clock time per episode than direct VLM control. In real-world experiments, it performs fine manipulation independently and achieves over 85% success on complex reasoning and in-context learning tasks with VLM guidance.

---

### Top 3: GeoAuto: Output-Level Geometry Supervision for Driving VLAs
- **Priority Score**: `135 pts` | **Published**: `2026-12-09`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Feng Qiao, Wei Liu, Mingdian Liu et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.15210v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.15210v1)

**Executive Abstract**:
> Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geometry source remains in the inference loop. GeoAuto instead supervises geometry at the output level: the VLM predicts a metric point map from its own visual tokens, and an occupancy expert predicts class-agnostic occupancy and its scene flow. The targets are built offline from LiDAR and 3D boxes, and all geometry heads are removed after training, so GeoAuto remains a camera-only VLA with the inputs and latency of its base model. In our ablation studies, output-level supervision improves planning at no inference cost, whereas input- and feature-level injection fail to improve planning despite adding 37-62% latency and nearly doubling memory usage. Moreover, output-level supervision is effective only when the target is class-agnostic and its gradients reach a fully trained vision encoder. GeoAuto achieves the best planning results among compared methods on nuScenes without ego status, the highest driving score on Bench2Drive, and the highest PDMS on NAVSIM.

---

### Top 4: LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze
- **Priority Score**: `120 pts` | **Published**: `2026-12-09`
- **Focus Tracks**: `#humanoid` `#locomotion`
- **Key Authors**: Fan Yang, David Hoeller, Mitja Alge et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.15247v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.15247v1)

**Executive Abstract**:
> Humanoid navigation on rough terrain often uses perception, planning, and locomotion modules with fixed interfaces, or multi-stage teacher-student training. We present LoNG, which learns locomotion, navigation, and gaze in one policy and one training stage, without human motion references, a teacher policy, or pretrained modules. Learning them at once is hard: decisions range from subsecond balance corrections to route choices rewarded seconds later, and no label says where to look. LoNG separates these time scales in the objective: a dense stability channel and a sparse navigation channel each have their own critic and horizon. Navigation is learned from a goal reward that prescribes no path. Gaze is part of the action, guided by a self-supervised hindsight prior that rewards the head for having looked where the robot walked next. Each depth frame is reprojected into a robot-centric height grid that stays aligned as the head moves. In simulation, LoNG reaches 80.9% of goals on terrain with obstacles and mazes, against at most 20.2% with the same reward at a shared horizon. On the robot, one policy walks over stairs, detours around obstacles, and reaches goals beyond 20 m.

---

### Top 5: AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots
- **Priority Score**: `120 pts` | **Published**: `2026-12-09`
- **Focus Tracks**: `#humanoid` `#locomotion`
- **Key Authors**: Karam Daaboul, Viktor Wiberg, Erik Wallin et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.15111v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.15111v1)

**Executive Abstract**:
> Robot learning for machines operating in complex physical environments requires simulation of coupled dynamics, contact, and material deformation. Integrating such models into learning environments, however, demands expertise in both computational physics and robotics. AGX Cave is a framework that connects physics-based simulation with configurable robot-learning environments. Built on AGX Dynamics and OpenPLX, it separates reusable physical models and robot assets from scene composition, task definitions, and learning workflows. The framework supports articulated machines interacting with objects and deformable terrain, as illustrated through RL and imitation learning in applications ranging from robotic manipulation and locomotion to forestry, space robotics, and excavation. In simulation, excavation experiments show how soil properties affect learned bucket-filling behaviour and rock-capturing success. For repeated truck loading, a high-level policy selects among independently trained RL policies to solve a long-horizon task in which each scoop reshapes the pile for the next. For humanoid locomotion, training on yielding ground produces a gait better adapted to changes in support as the foot deforms the ground. AGX Cave thus provides a common framework for investigating robot learning in settings where physical interactions are central to the task. AGX Cave is open source on GitHub: https://github.com/Algoryx/agxcave

---

