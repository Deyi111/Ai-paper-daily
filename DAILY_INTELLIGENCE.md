# 🤖 Embodied AI & Robotics Frontier Briefing (2026-11-30)

> *Automated Intelligence Briefing generated via custom ETL scoring pipeline. Prioritizes foundation models, manipulation, locomotion, and physical AI systems.*

---

### Top 1: POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception
- **Priority Score**: `160 pts` | **Published**: `2026-11-26`
- **Focus Tracks**: `#humanoid` `#world model` `#locomotion`
- **Key Authors**: Yiming Ren, Yichuan Yu, Aoru Xue et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.36413v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.36413v1)

**Executive Abstract**:
> Humanoid tennis requires accurate 3D perception and coordinated whole-body control, yet existing systems rely heavily on motion-capture infrastructure, limiting their deployment on ordinary courts. We present POINT, a unified perception-to-action framework that enables reactive humanoid tennis using a single external LiDAR and onboard proprioception. To recover continuous 3D world states from sparse, asynchronous observations, POINT combines multimodal humanoid localization with physics-guided ball tracking, integrating proprioceptive motion, contact constraints, and bounce-aware trajectory refinement. To address uncertain interception decisions, we further introduce an Outcome-Aware Interception Planner that learns contact-time preferences and employs a rollout-supervised Contact-Event World Model to predict racket-ball interactions and return outcomes. This enables execution-aware plan selection from online observations without privileged future information. Under simulated perception, POINT achieves a 79.0% task-return rate, compared with 53.9% for our LATENT reproduction. On a regulation-size outdoor tennis court, POINT achieves a 70% racket-contact rate and a 20% successful-return rate across 20 trials with unmodified balls traveling at approximately 13.1 m/s, despite restricted robot locomotion.

---

### Top 2: Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability
- **Priority Score**: `120 pts` | **Published**: `2026-11-26`
- **Focus Tracks**: `#humanoid` `#locomotion`
- **Key Authors**: Junyi Li
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.36684v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.36684v1)

**Executive Abstract**:
> Safe locomotion remains a challenge for humanoid robots navigating environments with obstacles. Although learning-based locomotion controllers enable effective velocity tracking, they do not necessarily ensure navigation safety. This project develops a learning-based safety filtering framework to reduce collisions while maintaining the velocity-tracking capabilities of a nominal locomotion controller. The proposed safety filter maps visual observations and LiDAR point clouds and nominal velocity commands to safe ones. The filter is based on Hamilton-Jacobi reachability and is trained using actor-critic algorithms. The actor estimates the safest policy and the critic estimates the safety of that policy at different states. We evaluate vision-based, LiDAR-based, and multimodal safety filters, and the results demonstrate that they improve navigation safety. The LiDAR-Vision safety filters achieve the highest navigation success rate, the lowest collision rate, and the largest minimum obstacle distance, highlighting the benefits of combining complementary sensing modalities for safe navigation. We further deploy the framework on a Unitree G1 humanoid after fine-tuning the filters using trajectories collected from physical demonstrations. These findings show the potential of learning-based safety filtering and multimodal sensing for safer humanoid locomotion.

---

### Top 3: LEAP: Lean as Policy for Verifiable Robot Control
- **Priority Score**: `115 pts` | **Published**: `2026-11-26`
- **Focus Tracks**: `#vision-language-action` `#teleoperation`
- **Key Authors**: Weichen Fan, Kairui Hu, Haiwen Diao et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.36564v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.36564v1)

**Executive Abstract**:
> A manipulation task such as picking up a mug admits many valid actions: the mug can be grasped by its handle or its rim and lifted along countless paths. Yet vision-language-action models, Code-as-Policies and human teleoperation each generate a single action whose validity is found only by running it on the robot. We argue for the opposite order: first define all valid actions, then choose one. We introduce LEAP (Lean-as-Policy), in which a language-model agent writes the feasible set of a task as a Lean 4 action family over a shared library of physical laws, separating goal, physics and embodiment constraints from user preferences. An objective selects one member of the set, which is checked against the same specification before the robot moves, using exact interval arithmetic and, optionally, the Lean kernel; the check covers only what the family states. Lean thus serves as a unified representation of actions. We instantiate it in LEAP-Harness, which writes feasible actions in Lean from observations and an instruction, then samples verified joint commands. We validate its effectiveness on RoboDojo, RoboCasa365, and LIBERO-Pro.

---

### Top 4: MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies
- **Priority Score**: `95 pts` | **Published**: `2026-11-26`
- **Focus Tracks**: `#vision-language-action`
- **Key Authors**: Hongze Fu, Shaolong Li, Byeongju Woo et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.36715v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.36715v1)

**Executive Abstract**:
> Robot manipulation often requires memory of earlier events, such as how many objects have been placed into a bin. A common memory for vision-language-action policies is a sparse set of sampled past frames. However, frames miss what happens between the sampled instants, and denser sampling raises the computational cost with every added frame. We introduce MotionMEM, which augments the frame memory with self-supervised motion tokens that record the changes between the sampled frames. A motion encoder, built on a frozen video VAE, summarizes each completed window of video into a single token. It is trained to reconstruct the rest of a window from its first frame, so the token captures what changed rather than appearance. On four motion-centric tasks derived from RoboMME, with the memory injected by modulation, adding frames to $π_{0.5}$ stops helping at 45% success, even with eight times the memory. In contrast, MotionMEM reaches 54% with about one sixth of those tokens. Frozen video features and an encoder trained by the action loss alone do not close this gap. The gain carries over to context injection on the same tasks, and to the 16 general memory tasks of RoboMME. Project website: https://hongzefu.github.io/motionmem

---

### Top 5: LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?
- **Priority Score**: `90 pts` | **Published**: `2026-11-26`
- **Focus Tracks**: `#vla`
- **Key Authors**: Yuxiang Xie, Chenyu Zhang, Ho-Jui Fang et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2611.36670v1) | [PDF Fulltext](http://arxiv.org/pdf/2611.36670v1)

**Executive Abstract**:
> General-purpose multimodal agents increasingly serve as robot policies that perceive, reason, and act through tools, but whether they use their own failures to improve subsequent actions remains unclear. Existing evaluations conflate clean execution with recovery, while success over repeated attempts can improve through resampling alone. We introduce LEAF (Learning From Failure Benchmark), comprising 40 manipulation tasks built around hidden traps that cannot be resolved by blindly repeating the initial strategy. LEAF supports interchangeable agent and robot harnesses above one MCP interface, while a fine-grained evaluator separates clean success, in-attempt repair, and cross-attempt recovery against memory-free controls. Evaluations establish causal diagnosis as the primary bottleneck for frontier agents: revealing the hidden cause largely eliminates their errors, while weaker agents struggle with diagnosis and execution. VLA and WAM policies show limited recovery after success-only fine-tuning. Retaining interaction history consistently outperforms memory-free retries, yet agents rarely restore undone subgoals and often rationalize subtle anomalies into false completion claims. LEAF-Lite, a prompt-only robot harness derived from these insights, achieves the highest observed first- and three-attempt success rates in our controlled harness comparison while reducing token use. We release the benchmark, code, interface, and over 6 million labeled replay frames with agent reasoning traces.

---

