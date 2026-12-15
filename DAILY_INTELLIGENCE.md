# 🤖 Embodied AI & Robotics Frontier Briefing (2026-12-15)

> *Automated Intelligence Briefing generated via custom ETL scoring pipeline. Prioritizes foundation models, manipulation, locomotion, and physical AI systems.*

---

### Top 1: SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning
- **Priority Score**: `165 pts` | **Published**: `2026-12-14`
- **Focus Tracks**: `#humanoid` `#world model` `#reinforcement learning`
- **Key Authors**: Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.22962v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.22962v1)

**Executive Abstract**:
> General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid motion tracking as a safety-constrained optimal control problem and solves its epigraph form via bilevel optimization. In the inner problem, we learn a budget-conditioned tracking policy through a differentiable world model. The budget specifies how much tracking performance may be sacrificed to ensure safety. In the outer problem, we search for the optimal budget. Our experiments show that the proposed method enables a single policy to track highly agile human motions on a physical humanoid robot while maintaining safety in dynamic environments. The demos are at https://supersafe-humanoid.github.io/

---

### Top 2: AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots
- **Priority Score**: `135 pts` | **Published**: `2026-12-14`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Wenrui Bao, Anh Dao, Chetan Choudhary et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.22959v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.22959v1)

**Executive Abstract**:
> Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires precise control rather than reasoning, and that analytic primitives and the VLA have different strengths across atom types. Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls. An LLM planner translates the instruction into a task-level plan, each atom is executed by an analytic primitive or the frozen VLA according to their strengths, and an LLM agent is invoked only to recover from failures. Without task memory or fine-tuning, AtomHarness raises the success rate of a frozen $π_{0.5}$ by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0, and matches Harness VLA on LIBERO-PRO with one seventh of the LLM calls and about 80 times fewer input tokens.

---

### Top 3: Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs
- **Priority Score**: `135 pts` | **Published**: `2026-12-14`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Wenxuan Hu, Zhiguo Zeng
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.22954v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.22954v1)

**Executive Abstract**:
> Dual-system robot architectures pair a slow planner (System 2) that knows what to manipulate and where it is with a fast vision-language-action (VLA) policy (System 1) that knows how. VLAs fine-tuned from a few demonstrations fail when an object is moved from its demonstrated position, yet current interfaces carry no coordinate frame, require training the low-level policy, or take the skill away from it. We propose a geometric interface. Once per episode, System 2 sends the identities of the grasped object and the placement target and their offsets from the demonstrated positions. System 1 is the frozen VLA inside a test-time kinematic re-anchoring wrapper that maps the policy's state and images into the training frame, maps its actions back through the robot's kinematics, and hands the anchor from the object to the target as transport progresses. The interface is training-free and model-agnostic; with real images it adds under 1% to per-step latency. On LIBERO-PRO's pure position shifts of 7-28 cm, the state-reading pi0.5 rises from 335 to 713 of 750 scenes (95%) when a consistent view is synthesized from one fixed camera with true masks and offsets, and to 706 with deployable perception and no large language model (LLM). Under the official LIBERO-PRO position protocol, which swaps objects, true offsets raise the same policy from 269 to at least 1151 of 2000 episodes with simulator-rendered training-frame views, and a state-free pi0.5 from 692 to 1133 with real images; on a simulated 5-DoF arm, with such views, they raise a single-position SmolVLA from 26 to 235 of 256. Offset errors of 5 mm caused no measurable loss. On an agentic harness's scenes, a two-call harness on the interface solves 10 of a step-by-step planner's 17 at a twentieth of its LLM cost. Geometric messages are a training-free first tier for frozen VLAs, to try before step-by-step planning.

---

### Top 4: Direct Text-Driven Humanoid Control as Motion Diffusion
- **Priority Score**: `135 pts` | **Published**: `2026-12-14`
- **Focus Tracks**: `#humanoid` `#world model`
- **Key Authors**: Zichong Meng, Zeyu Han, Huaizu Jiang
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.22772v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.22772v1)

**Executive Abstract**:
> Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation. Both paradigms still rely on a separately trained tracker, incurring heavy compute and semantic degradation when plans cannot be tracked, or imitation errors that guarantee neither physical stability nor text alignment. We eliminate the separate tracking policy with DIRECT, training a direct text-driven humanoid controller in motion space as a motion diffusion model. Combining a denoising Transformer, a closed-loop proprioceptive action head, and a SuperMimic-style differentiable world model into one composite denoiser allows closed-loop actions to be learned implicitly without tracking teachers or action demonstrations. Operating in motion space further unlocks training and post-training in a pretrained motion representation space: frozen text-to-motion retrieval (TMR) perceptual and text-alignment supervision accelerates convergence by 3x in motion quality (FID) and over 5x in text alignment, while extending Representation Distribution Matching (RDM) to the motion domain enables teacher-free post-training for direct one-step generation from text. In practice, DIRECT cuts training compute by over 1,000x relative to two-stage pipelines while supporting both fast generation and zero-shot tracking. On BONES-SEED, one-step DIRECT substantially outperforms UniPhys and surpasses KIMODO + SONIC across train-only (156.6 vs. 205.4 FID; 72.7% vs. 58.5% whole-set R@3) and held-out evaluators (92.0% vs. 88.3% full-data and 87.3% vs. 86.2% test-only R@3). DIRECT also deploys zero-shot on a real Unitree G1 and extends to the physics-based SOMA character, while the zero-noise base model achieves 99.3% zero-shot tracking success with lower local pose error than SONIC (21.0 vs. 28.7 mm MPJPE).

---

### Top 5: ImPress: Imitation Learning from VR Human Demonstrations via Contact Pressure-Guided Retargeting
- **Priority Score**: `110 pts` | **Published**: `2026-12-14`
- **Focus Tracks**: `#reinforcement learning` `#dexterous manipulation`
- **Key Authors**: Yuemin Mao, Richard Xu, Uksang Yoo et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.22931v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.22931v1)

**Executive Abstract**:
> Dexterous manipulation depends on how the hand interacts with an object and how the object interacts with its surroundings. Contact pressure provides a representation of these interactions and can guide their transfer from humans to robots. We present ImPress, a framework built around contact pressure for learning dexterous robot manipulation from immersive virtual reality (VR) human demonstrations. First, the ImPress demonstration collection pipeline lets operators demonstrate manipulation tasks directly inside a physics simulator, recording dense contact pressure fields without instrumenting the hands or objects. The resulting ImPress dataset contains 7,100 demonstrations of 71 contact-rich manipulation tasks. Each demonstration records hand-object and, where present, object-object contact pressure, and can be replayed directly in simulation. Second, the ImPress retargeting pipeline uses the recorded pressure to guide where each robot makes contact during model predictive path integral (MPPI) control, without requiring correspondence between human and robot hand parts. Across eight tasks and three robot end effectors, it achieves a success rate of 72.4% compared with 32.0% for the strongest baseline and leads on every task-embodiment pair. Third, the ImPress policy learning pipeline trains diffusion policies on the retargeted trajectories and fine-tunes them with reinforcement learning, using a reward that preserves the robot's contacts from its own successful executions. On unseen object configurations, contact-guided reinforcement learning improves average success from 32.9% with behavior cloning to 55.7%, versus 52.1% for motion-guided RL, with higher average success on all tasks. Project videos are at https://vr-impress.github.io/.

---

