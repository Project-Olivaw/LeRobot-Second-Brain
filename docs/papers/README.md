# Related papers and projects

A reading list for taking the SO-100 work in this vault further. Every link was opened when the entry
was added. **Read first** marks the four to start with. For reading by build phase (course lectures and
book chapters) see [archive/reading-list](../../archive/reading-list.md); this list is the papers.

## Why did ACT work on one task and fail on another?

| | Paper | What to take from it for this robot |
| --- | --- | --- |
| **Read first** | Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware.* RSS, 2023. [link](https://arxiv.org/abs/2304.13705) | ACT itself: what action chunking and temporal ensembling fix, and the precision its tasks reached, to set against the Fool's mate post-mortem and the note on small objects. |
| **Read first** | Annie Xie, Lisa Lee, Ted Xiao, Chelsea Finn. *Decomposing the Generalization Gap in Imitation Learning for Visual Robotic Manipulation.* arXiv, 2023. [link](https://arxiv.org/abs/2307.03659) | Measures which changes (camera position, table, lighting, distractors) hurt a visual policy most; the study behind the lessons on camera order and on a policy not surviving a new table. |
| | Ajay Mandlekar, Danfei Xu, Josiah Wong, et al. *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation.* CoRL, 2021. [link](https://arxiv.org/abs/2108.03298) | How demonstration quality, dataset size and checkpoint selection change outcomes, to read with `lessons/good-dataset-rules`. |
| | Suneel Belkhale, Yuchen Cui, Dorsa Sadigh. *Data Quality in Imitation Learning.* arXiv, 2023. [link](https://arxiv.org/abs/2306.02437) | A definition of good data as consistent actions over varied states, which says what to vary and what to hold fixed in the scene kit. |
| | Wilbert Pumacay, Ishika Singh, Jiafei Duan, Ranjay Krishna, Jesse Thomason, Dieter Fox. *THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation.* RSS, 2024. [link](https://arxiv.org/abs/2402.08191) | A list of perturbations to test a policy against one at a time, a template for an evaluation sheet in `workflows/10-evaluate`. |
| | Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, Kamyar Ghasemipour, Chelsea Finn, Ayzaan Wahid. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity.* arXiv, 2024. [link](https://arxiv.org/abs/2410.13126) | What it took to make precise tasks work on similar hardware: far more data and a diffusion policy, a realistic bar for a retry of the chess task. |

## What is inside SmolVLA and the models around it?

| | Paper | What to take from it for this robot |
| --- | --- | --- |
| **Read first** | Mustafa Shukor, Dana Aubakirova, Francesco Capuano, et al. *SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics.* arXiv, 2025. [link](https://arxiv.org/abs/2506.01844) | The model behind the medicaments result: its camera inputs, its action expert and asynchronous inference, and ablations that explain the camera-slot lessons. |
| | Andrés Marafioti, Orr Zohar, Miquel Farré, et al. *SmolVLM: Redefining Small and Efficient Multimodal Models.* arXiv, 2025. [link](https://arxiv.org/abs/2504.05299) | The vision-language backbone of SmolVLA, including how it compresses image tokens, which limits how small an object the policy can see. |
| | Kevin Black, Noah Brown, Danny Driess, et al. *π0: A Vision-Language-Action Flow Model for General Robot Control.* RSS, 2025. [link](https://arxiv.org/abs/2410.24164) | The design SmolVLA scales down: a pretrained vision-language model plus a flow-matching action expert. |
| | Physical Intelligence, Kevin Black, Noah Brown, et al. *π0.5: a Vision-Language-Action Model with Open-World Generalization.* arXiv, 2025. [link](https://arxiv.org/abs/2504.16054) | Training on mixed data sources and predicting subtasks before actions, the larger version of the two-instruction demo. |
| | Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, Maximilian Nickel, Matt Le. *Flow Matching for Generative Modeling.* ICLR, 2023. [link](https://arxiv.org/abs/2210.02747) | The training objective of the action expert in SmolVLA and π0. |
| | Cheng Chi, Zhenjia Xu, Siyuan Feng, Eric Cousineau, Yilun Du, Benjamin Burchfiel, Russ Tedrake, Shuran Song. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion.* RSS, 2023. [link](https://arxiv.org/abs/2303.04137) | The policy-level argument for generative action heads, and a baseline between ACT and a VLA that trains on the desktop GPU. |
| | Karl Pertsch, Kyle Stachowicz, Brian Ichter, Danny Driess, Suraj Nair, Quan Vuong, Oier Mees, Chelsea Finn, Sergey Levine. *FAST: Efficient Action Tokenization for Vision-Language-Action Models.* arXiv, 2025. [link](https://arxiv.org/abs/2501.09747) | The other way to produce actions from a language model, as compressed tokens, used by the π0-FAST checkpoints in openpi. |
| | Anthony Brohan, Noah Brown, Justice Carbajal, et al. *RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control.* arXiv, 2023. [link](https://arxiv.org/abs/2307.15818) | The paper that named the model family, useful background for the "From Token to Torque" talk. |

## How do a slow policy and a fast arm work together, and how are instructions followed?

| | Paper | What to take from it for this robot |
| --- | --- | --- |
| | Kevin Black, Manuel Y. Galliker, Sergey Levine. *Real-Time Execution of Action Chunking Flow Policies.* NeurIPS, 2025. [link](https://arxiv.org/abs/2506.07339) | Real-time chunking: generate the next chunk while the current one runs and keep them consistent, the fix for the bursty inference noted in the lessons. |
| | Lucy Xiaoyang Shi, Brian Ichter, Michael Equi, et al. *Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models.* ICML, 2025. [link](https://arxiv.org/abs/2502.19417) | A high-level model that turns a request into short commands for a low-level policy, the structure behind typing a subtask during the live demo. |

## How should success be measured, and what comes after imitation?

| | Paper | What to take from it for this robot |
| --- | --- | --- |
| **Read first** | Hadas Kress-Gazit, Kunimatsu Hashimoto, Naveen Kuppuswamy, Paarth Shah, Phoebe Horgan, Gordon Richardson, Siyuan Feng, Benjamin Burchfiel. *Robot Learning as an Empirical Science: Best Practices for Policy Evaluation.* arXiv, 2024. [link](https://arxiv.org/abs/2409.09491) | How to run and report real-robot evaluations (fixed initial conditions, enough trials, failure categories), so that a figure such as "80 to 90 percent" is tied to one policy and one protocol. |
| | Jianlan Luo, Charles Xu, Jeffrey Wu, Sergey Levine. *Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning.* arXiv, 2024. [link](https://arxiv.org/abs/2410.21845) | Reinforcement learning on the real arm with human corrections, the route past the ceiling of imitation that LeRobot already supports. |
| | Stéphane Ross, Geoffrey J. Gordon, J. Andrew Bagnell. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning.* AISTATS, 2011. [link](https://arxiv.org/abs/1011.0686) | DAgger, the reason to record corrections during policy runs instead of only more clean demonstrations. |

## Open-source projects and datasets

| Project | What to read in it |
| --- | --- |
| [LeRobot](https://github.com/huggingface/lerobot) and its [documentation](https://huggingface.co/docs/lerobot) | The source of truth for commands; the policy implementations are the best commentary on the papers above. |
| LeRobot guides: [SmolVLA](https://huggingface.co/docs/lerobot/smolvla), [Real-Time Chunking](https://huggingface.co/docs/lerobot/rtc), [asynchronous inference](https://huggingface.co/docs/lerobot/async), [HIL-SERL](https://huggingface.co/docs/lerobot/hilserl), [LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/lerobot-dataset-v3) | The practical side of each technique, with the flags to use. |
| [openpi](https://github.com/Physical-Intelligence/openpi) | Physical Intelligence's released checkpoints and fine-tuning code for π0 and its variants. |
| [Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) | NVIDIA's open generalist policy, another model LeRobot can fine-tune. |
| [SimplerEnv](https://github.com/simpler-env/SimplerEnv) | Simulated evaluation built to track real-world results, a way to compare policies without wearing out servos. |
| [Open X-Embodiment](https://arxiv.org/abs/2310.08864) and [DROID](https://arxiv.org/abs/2403.12945) | The large datasets the generalist models are pretrained on, and examples of how scenes and viewpoints are varied. |
| [Robot Learning course, ETH Zürich](https://cvg.ethz.ch/lectures/Robot-Learning/) | The course the archived reading list follows. |
| [MIT 6.S184: Flow Matching and Diffusion Models](https://diffusion.csail.mit.edu) | Notes and labs for the mathematics of the action expert. |

## Where this could go next

- **An evaluation protocol in the vault.** Write one from Kress-Gazit et al. and the perturbation list of THE COLOSSEUM, and rerun the medicaments policy under it.
- **Real-time chunking on the live demo.** Enable it following Black et al. and the LeRobot guide, and measure the pauses it removes.
- **Robustness to the rig moving.** Use Xie et al. to choose what to vary when recording (camera pose, table, lighting), then test the cubes task on a new table.
- **Retry the chess task with the right tools.** Combine the lessons of ALOHA Unleashed (more data, a generative action head) with corrections recorded in the DAgger or HIL-SERL style.

## Resumen (ES)

Lista de lectura de papers y proyectos para el trabajo con el SO-100: por qué ACT funcionó o falló,
qué hay dentro de SmolVLA y π0, ejecución en tiempo real, evaluación, y qué viene después de la
imitación. Empieza por los cuatro marcados **Read first**. Cada enlace se abrió al agregarlo.
