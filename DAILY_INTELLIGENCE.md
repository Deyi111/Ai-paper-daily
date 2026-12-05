# 🤖 Embodied AI & Robotics Frontier Briefing (2026-12-05)

> *Automated Intelligence Briefing generated via custom ETL scoring pipeline. Prioritizes foundation models, manipulation, locomotion, and physical AI systems.*

---

### Top 1: RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model
- **Priority Score**: `155 pts` | **Published**: `2026-12-03`
- **Focus Tracks**: `#humanoid` `#world model` `#teleoperation`
- **Key Authors**: Chenhui Dong, Zhipeng Wang, Haozhe Xu et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.06159v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.06159v1)

**Executive Abstract**:
> Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control. RoboMo employs modality-specific representations to extract semantic information from text and hierarchical temporal features from music. These representations guide a latent-space conditional diffusion model to denoise Gaussian noise and generate latent motion sequences. To support long-horizon generation, a motion masking mechanism unifies conditional motion generation and motion prediction. Building on this mechanism, semantic decomposition breaks long textual instructions into local semantic segments and generates corresponding motion segments, while context-conditioned motion prediction generates smooth transitions between consecutive segments. However, kinematic plausibility alone does not guarantee stable physical execution. To address this issue, we construct a differentiable robot world model guided by a motion tracking policy to perform dynamical rollouts of generated motions. The resulting tracking errors are backpropagated through the differentiable model to guide the generated motion distribution toward dynamically feasible regions. Extensive experiments on text-driven motion generation and music-driven dance generation demonstrate that RoboMo generates diverse, long-horizon whole-body motions. Simulation and real-world results further show that the proposed motion-tracking-policy-guided physical feedback optimization improves the physical executability of generated motions. Project website:https://Robo-Mo.github.io.

---

### Top 2: StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion
- **Priority Score**: `150 pts` | **Published**: `2026-12-03`
- **Focus Tracks**: `#humanoid` `#reinforcement learning` `#locomotion`
- **Key Authors**: David Müller, Sammy Christen, Dario Mylonopoulos et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.06111v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.06111v1)

**Executive Abstract**:
> Robotic characters require believable, stylized locomotion under precise velocity control. Their style is usually defined by animators, who can typically author only a few gait cycles per character, and these often differ in period, phase, and contact timing. Existing approaches struggle in this sparse setting: motion blending degrades when clips are misaligned, procedural gait generators are tailored to specific morphologies, and adversarial imitation learning suffers from style degradation under unseen velocity commands. We introduce StyleWarp, a two-stage framework that achieves fine-grained velocity control across diverse robot morphologies while preserving artistic style. First, an encoder-decoder gait model, trained jointly with a learned phase warp, aligns a sparse set of gait cycles and their contact timings to synthesize kinematic references across continuous velocity commands. Second, a reinforcement learning (RL) policy conditioned on the model's latent code learns to track these references in simulation. In simulated experiments with three morphologically diverse robots, our method produces more plausible references and more accurate velocity tracking than motion blending and adversarial imitation learning. We then demonstrate the resulting policies on all three robots in the real world. Finally, we show that our method enables stylized, velocity-controllable locomotion on a simulated humanoid from only a few gait cycles of the 100STYLE dataset.

---

### Top 3: Introspective Features for Failure Prediction in Vision-Language-Action Models
- **Priority Score**: `135 pts` | **Published**: `2026-12-03`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Ziyao Shangguan, Ann Song, Tesca Fitzgerald
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.06308v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.06308v1)

**Executive Abstract**:
> Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations. However, the predictive value of relationships among internal signals, such as attention weights, value vectors, and hidden states, and their evolution during execution remains underexplored. We hypothesize that these patterns can support early and accurate prediction of a VLA's eventual failure. To capture these patterns, we introduce WAIT features, a set of hypothesis-driven introspective features organized around four categories: World Sensitivity, Attention-Attribution Agreement, Internal Coordination, and Temporal Consistency. We then learn temporal patterns over these features using episode-level outcome labels. Across three policy families and two LIBERO-based task settings, our models predict failures earlier and more accurately than existing methods and generalize to unseen tasks.

---

### Top 4: Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates
- **Priority Score**: `135 pts` | **Published**: `2026-12-03`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.06252v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.06252v1)

**Executive Abstract**:
> Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance gap. To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success. We find that agents can autonomously discover and fix subtle data flaws such as long pauses, ambiguous strategies and error-prone motions. Across 25 tasks on nine benchmarks, with policies from state-based BC-RNN to the vision-language-action models SmolVLA and $π_{0.5}$, average robot policy success on the eleven single tasks rises from 34.5% with the benchmarks' published data and training recipes to 98.0% with Agentic Data Curation, and some policies trained in simulation can transfer to real robots zero-shot.

---

### Top 5: Language to Co-Design (L2D): Towards Self Evolving Robots
- **Priority Score**: `130 pts` | **Published**: `2026-12-03`
- **Focus Tracks**: `#humanoid` `#quadruped`
- **Key Authors**: Kehlani Fay, Michael Tolley, Sha Yi et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.06259v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.06259v1)

**Executive Abstract**:
> Designing a robot requires expertise in both complex mechanics and control, and relies on slow cycles of guessing, prototyping, and testing to find where design and behavior align. This raises a fundamental question: can robot design be made as simple as describing what we want a robot to do? We present Language to Co-Design (L2D), a training-free co-design framework that turns a prompt and a starting robot into an optimized design and controller, along with manufacturable parts. L2D introduces 1) prompt-to-design proposals grounded in measured physics, where language decides what to change and simulation decides how much; 2) a general co-design space across arms, grippers, hands, quadrupeds, and humanoids, spanning kinematics, motors, added joints, and continuous contact shapes; and 3) a training-free path from prompt to fabrication, in which added parts are optimized under simulated loads, 3D printed, and deployed on hardware. We demonstrate L2D on 15 tasks across five robot families, with two tasks on real hardware. Real and simulation results are available on our project website.

---

