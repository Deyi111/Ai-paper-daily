# 🤖 Embodied AI & Robotics Frontier Briefing (2026-12-01)

> *Automated Intelligence Briefing generated via custom ETL scoring pipeline. Prioritizes foundation models, manipulation, locomotion, and physical AI systems.*

---

### Top 1: Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model
- **Priority Score**: `225 pts` | **Published**: `2026-11-30`
- **Focus Tracks**: `#humanoid` `#world model` `#quadruped` `#reinforcement learning` `#locomotion`
- **Key Authors**: Matthias Heyrman, Marco Hutter
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.41771v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.41771v1)

**Executive Abstract**:
> Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. However, the terrain is generated before training and is therefore already known in simulation. We present terrain-grounded imagination (TGI), in which the world model only learns how the robot responds to a pre-generated terrain, and rewards, terminations, and robot perception are computed from differentiable queries of the terrain geometry. New terrain or perception changes the query rather than what the world model learns. Policies are trained on 3D terrains that require contact-rich locomotion for climbing, and we demonstrate using 3D perception to pass under overhangs. A world model that predicts the contact force on every body of the robot also makes rewards on contact forces available in imagination, and cutting the gradient at terrain edges reduces falls. Compared to training in simulation with proximal policy optimization (PPO), TGI policies match or exceed its success rate, with more falls for the humanoid. Training for the same number of iterations takes 6.1x less time for humanoid locomotion on 2.5D terrain and 4.9x less time for contact-rich quadruped locomotion, for which PPO uses default settings.

---

### Top 2: RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience
- **Priority Score**: `175 pts` | **Published**: `2026-11-30`
- **Focus Tracks**: `#world model` `#vision-language-action` `#vla`
- **Key Authors**: Jiaqi Li, Guangming Wang, Shuntian Zheng et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.41672v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.41672v1)

**Executive Abstract**:
> Vision-language-action (VLA) policies generate actions from current observations, which can be brittle under distribution shift due to the lack of reliable guidance about future interaction outcomes. World models provide such foresight by predicting future states, but add training or test-time cost. Retrieval offers a training-free alternative, yet memory-based methods often reuse recorded actions tied to the original scene geometry, while geometry-aware alternatives typically require heavier 3D perception. We observe that successful trajectories contain two distinct signals: a scene-specific motion path and the relative gripper--object geometry that defines successful interaction. The path may become invalid after scene and position changes, while the relative geometry can remain transferable and serve as a future target even in unseen cases. Based on this insight, we propose RAAG, a training-free framework that augments frozen VLAs with future targets retrieved from successful memories. RAAG retrieves geometrically compatible experience using gripper--object relations, retargets successful relations to the current scene, and gates guidance by policy risk and retrieval reliability. The frozen VLA still determines how to reach these targets, avoiding brittle action reuse. Across five benchmarks, two simulators, and a real robot, RAAG substantially improves frozen VLAs under distribution shifts, raising OpenVLA-OFT's success rate from 24.0% to 69.6% on ManiSkill3 OOD. These gains come with modest inference overhead of 38.6% additional latency on a single GPU and only 3.0 ms on dual GPUs, where retrieval runs in parallel with VLA inference. Code and data are available at https://github.com/JiaqiLi404/RAAG

---

### Top 3: Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections
- **Priority Score**: `135 pts` | **Published**: `2026-11-30`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Jae Hun Hwang, Yechan Seo, Hong-In Won
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.41730v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.41730v1)

**Executive Abstract**:
> Changing a robot's gripper can reduce manipulation success even when the task stays the same. We tested public checkpoints from five vision-language-action (VLA) policies in LIBERO simulation. Swapping the gripper's appearance and its physics separately revealed which change caused the larger loss for each policy. Across 12 original policy-gripper pairs, that comparison identified the better of two corrections: changing the wrist image or adjusting the gripper setup. One of four labels reversed on replication, so direct trials remain important when choosing a correction. For a rotated base frame, six probe motions let us calibrate commands for four relative-action policies without retraining. At $15^\circ$ yaw, successes rose from 18-74 to 87-114 per 120 episodes. Changes in wrist-image features ranked visual risk before execution, but missed failures caused by gripper physics. Two undocumented OpenVLA evaluation settings together changed success by 20 percentage points.

---

### Top 4: WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception
- **Priority Score**: `135 pts` | **Published**: `2026-11-30`
- **Focus Tracks**: `#humanoid` `#vla`
- **Key Authors**: Yutian Zhang, Siyuan Ma, Runhan Huang et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.41697v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.41697v1)

**Executive Abstract**:
> Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-manipulation built around an evolving agentic harness that unifies experience memory, reusable skills, world-model planning, and active perception. During execution, an agentic orchestrator schedules skill reuse, predictive planning, active observation, and failure recovery over a shared whole-body command interface; between deployment rounds, verified successes, recoveries, and failure guards consolidate into memory and skills without updating model weights. World-model planning forecasts visual outcomes to select effective actions locally and offload routine foundation-model queries, while active perception coordinates body motions to bring initially unseen targets into view and verify task geometry before acting. In simulation, WB-RSI continually improves across deployment rounds, substantially boosting task completion while cutting foundation-model calls and token costs. On a physical Unitree G1 humanoid, WB-RSI achieves 90\% mean success across five whole-body loco-manipulation tasks, outperforming leading VLA, WAM, and agentic baselines.

---

### Top 5: Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals
- **Priority Score**: `135 pts` | **Published**: `2026-11-30`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Aditya Parameshwaran, Nianyi Li, Yue Wang
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.41679v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.41679v1)

**Executive Abstract**:
> Vision-language-action (VLA) policies are developed mostly in quasi-static scenes and degrade sharply once the target object moves. The action chunks that realize the same grasp differ for every object velocity, and standard fine-tuning leaves the policy to learn this dependence from limited motion diversity. We propose Kinematic Residual Adaptation (KRA), which removes the predictable part of this dependence from the learning problem. KRA integrates a planning-time constant-acceleration forecast into object displacement over the action horizon and subtracts it from the translational targets of each demonstrated chunk. It then fine-tunes a pretrained flow-based VLA on the residual chunks and restores the same displacement after sampling. Training and generation are linked by an exact, invertible change of action coordinates that keeps the backbone's flow-matching objective and sampler. During execution, bounded velocity innovation adds a displacement-error correction without re-querying the policy. With simulator-state velocity, KRA raises the average success of a velocity-conditioned DynamicVLA on a low-clutter variant of the Dynamic Object Manipulation benchmark from 25.9\% to 30.8\%, improves three other VLA backbones, and increases moving-target tracking coverage at training and held-out speeds.

---

