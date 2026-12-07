# 🤖 Embodied AI & Robotics Frontier Briefing (2026-12-07)

> *Automated Intelligence Briefing generated via custom ETL scoring pipeline. Prioritizes foundation models, manipulation, locomotion, and physical AI systems.*

---

### Top 1: AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models
- **Priority Score**: `210 pts` | **Published**: `2026-12-04`
- **Focus Tracks**: `#humanoid` `#tactile sensing` `#vision-language-action` `#vla`
- **Key Authors**: Shichao Fan, Kun Wu, Zhuo Zhou et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.07450v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.07450v1)

**Executive Abstract**:
> Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce performance. These results suggest that uniformly processing all sensory tokens may be suboptimal because their relevance to action generation varies across task stages. To address this issue, we propose \ourmethod (\textbf{A}ction-Relevant \textbf{M}ultimodal \textbf{T}oken Routing via \textbf{E}xpert \textbf{C}hoice), a mixture-of-experts framework in which an always-on Shared Expert processes the complete multimodal sequence and an \emph{Expert-Choice Token Router} selects a subset of tokens for additional expert processing. We further introduce \emph{Temporal Motion-Saliency Guidance}, which uses temporal motion information to guide ECTR toward motion-salient tokens. % experiments result Experiments on long-horizon and visuo-tactile simulation benchmarks, as well as real-world tasks with a humanoid robot, show that \ourmethod improves manipulation performance over baseline methods and makes more effective use of tactile sensing in contact-rich manipulation.

---

### Top 2: Denoising Predictive Coding: End-to-End Generative World Models
- **Priority Score**: `135 pts` | **Published**: `2026-12-04`
- **Focus Tracks**: `#world model` `#vision-language-action`
- **Key Authors**: Dongwon Kim, Yeho Gwon, Gawon Seo et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.07941v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.07941v1)

**Executive Abstract**:
> World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.

---

### Top 3: LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation
- **Priority Score**: `135 pts` | **Published**: `2026-12-04`
- **Focus Tracks**: `#vision-language-action` `#vla`
- **Key Authors**: Bo Zhan, Junhao Tan, Rouru Ruan et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.07734v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.07734v1)

**Executive Abstract**:
> Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action policy that replaces free-form language with a canonical task ID and spends its capacity on perception and control. It couples a pretrained ConvNeXt V2 Atto encoder with prefix mixture-of-transformers fusion, flow-matching action chunks, and a learned proprioceptive source prior. On a frozen 500-case RoboTwin 2.0 suite, LiteVA reaches 78.5% success, 48.2 percentage points above SmolVLA's 30.3%, with 47$\times$ fewer parameters. The advantage carries over to a physical workcell: on four real-world manipulation tasks, LiteVA succeeds in 67 of 100 trials, against 50 for SmolVLA. The policy also fits an embedded budget: on a Jetson AGX Orin, a TensorRT build of the simulated-task checkpoint generates a 50-action chunk in 14.2 ms end to end, 8$\times$ faster than SmolVLA's 113.9 ms and within the 33.3 ms period of a 30 Hz controller. These results position compact, task-conditioned policies as a practical route to industrial manipulation.

---

### Top 4: AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction
- **Priority Score**: `125 pts` | **Published**: `2026-12-04`
- **Focus Tracks**: `#humanoid` `#reinforcement learning`
- **Key Authors**: Yufei Liu, Xieyuanli Chen, Zilong Zhang et al.
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.07435v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.07435v1)

**Executive Abstract**:
> Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse. The BFM exploits forward-backward representations and unsupervised reinforcement learning to embed body and object states in a shared latent space. Its policy follows reward, goal, and motion prompts using only proprioception and object pose. For multi-stage tasks, the agent combines measured latent behaviors with newly generated reward prompts to build state-feedback programs. It improves these programs based on trial outcomes and adds them to a persistent skill library when they pass designed completion criteria. In simulation, AgentHOI outperforms four recent interaction controllers on box pickup, carrying, pushing and kicking. Across four tasks without predefined callable skills, AgentHOI achieves 79.0% held-out success, against 69.9% for staged reward programs. Real-world demonstrations on a humanoid further show shelf placement with acquired skills, long-horizon box transport, object-free dancing, adaptation to changing goals, and recovery from falls, failed grasps, and human interference. These results indicate that AgentHOI can support the acquisition and reuse of new skills without updating the underlying controller. Project page: https://agenthoi.github.io/

---

### Top 5: TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation
- **Priority Score**: `95 pts` | **Published**: `2026-12-04`
- **Focus Tracks**: `#vision-language-action`
- **Key Authors**: Ziheng Xu, Huaidong Zhang
- **Direct Access**: [arXiv Abstract](http://arxiv.org/abs/2612.07906v1) | [PDF Fulltext](http://arxiv.org/pdf/2612.07906v1)

**Executive Abstract**:
> Long-horizon robotic manipulation requires consistent event intent across action chunks and control that responds to changes in execution tempo. Semantic events and action chunks operate at different timescales: one event can span multiple chunks, while the response to recent commands varies with interaction state. We introduce TempoLAM, an event-guided manipulation framework that combines stable event content with adaptive temporal conditioning. A causal Event Content Encoder (ECE) uses current observations, the instruction, and past-event memory to encode and hold the active event. A learned boundary head determines when to update this code and its memory. An Adaptive Temporal Mapper (ATM) summarizes timestamped visual changes and past commands to form an event-conditioned description of recent motion. The persistent event code and updated tempo context guide a pretrained vision-language-action policy through lightweight additive residuals. Experiments on RoboCasa365 and RoboDojo show improved task performance, event-semantic accuracy, and robustness to changes in execution tempo, while real-robot experiments further demonstrate gains over the baseline.

---

