# Charles (Chuck) Forsyth

**Director of Research Computing, UC Riverside | AI and HPC leader | Past Chair, UC Research IT Committee | Navy veteran**

I run research computing at UC Riverside: the cloud, cluster, storage, security and AI services behind about 1,000 researchers in 22 colleges and schools. I lead it as an executive and I still build it, now with a team of AI agents working under written specs, test gates and human approval.

[Website and CV](https://charles-forsyth.github.io/) | [LinkedIn](https://www.linkedin.com/in/chuckforsyth/) | [AI + HPC Field Manual](https://charles-forsyth.github.io/handbook/) | [Field Notes (12 reports)](https://charles-forsyth.github.io/papers/) | [Citable software (DOIs)](https://charles-forsyth.github.io/software/) | [ORCID](https://orcid.org/0000-0003-4872-0296)

---

## What I build

| Project | What it does |
| :--- | :--- |
| **[ursa-bifrost](https://github.com/UCR-Research-Computing/ursa-bifrost)** | Lets any AI assistant (Claude, Gemini, Codex, Hermes) work a Slurm cluster safely: one Go binary that is both an MCP server and a CLI, with typed, audited, read-mostly tools, Google sign-in and two-step approval for anything that spends money. |
| **[nrp-mcp](https://github.com/UCR-Research-Computing/nrp-mcp)** | Run research on the National Research Platform's Nautilus GPU cluster from your AI assistant, with NRP policy built in and single-use approval. |
| **[deep-research](https://github.com/charles-forsyth/deep-research)** | CLI and self-hosted workstation for Gemini Deep Research: cited reports, notebooks, briefs and audio, plus a Lab that checks a report's claims as real jobs on the HPC cluster. |
| **[ultra-workstation](https://github.com/charles-forsyth/ultra-workstation)** | A keyboard-driven AI operator desk: email, calendar, tickets, Slack, a work ledger and the cluster in one screen, with AI drafts under two-step approval. |
| **[Skywalker](https://github.com/charles-forsyth/Skywalker)** | Audit engine for UCR's research cloud: scans hundreds of Google Cloud projects for security risk, idle resources and AI spend; also a read-only MCP server. |
| **[UCR-HPC-Job-Gallery](https://github.com/charles-forsyth/UCR-HPC-Job-Gallery)** | 49 tested Slurm workflows across seven colleges and schools, from AlphaFold to the social sciences, with the index and gallery generated from the scripts. |
| **[squad-manager](https://github.com/charles-forsyth/squad-manager)** | Directed Agentic Engineering: squads of specialized AI agents (architect, test writer, DevOps, developer, security gatekeeper, user acceptance) that design, build, test and release software. |
| **[tpu-time-to-science](https://github.com/charles-forsyth/tpu-time-to-science)** | Empirical Roofline, OpenXLA compiler and cost benchmarks across NVIDIA V100, L4, Cloud TPU v5e and TPU v6e Trillium on a campus Slurm cluster ([interactive lab](https://charles-forsyth.github.io/tpu-time-to-science/), Zenodo DOI). |
| **[jev-decision-wall](https://github.com/charles-forsyth/jev-decision-wall)** | Independent open-source experiment (not affiliated with TypeSafe): ask 200 small yes/no questions at once via TypeSafe's Jev model and render a live heatmap in ~150-300 ms ([live demo](https://charles-forsyth.github.io/jev-decision-wall/)). |
| **[TPU-Demos](https://github.com/charles-forsyth/TPU-Demos)** | JAX/Flax demos for science disciplines on Google Cloud TPU v5e. |
| **[ClusterWand](https://github.com/UCR-Research-Computing/clusterwand)** | The public fork of ursa-bifrost: the same safe, typed MCP tools for any Slurm cluster over your own SSH login. |
| **[Telescope](https://github.com/charles-forsyth/telescope)** | Read-only Mac app for a research cloud fleet: spend, budgets, access and exposure, by way of the Skywalker MCP server. |
| **[Field Journal](https://github.com/charles-forsyth/field-journal)** | Offline-first Android field notebook: camera rangefinder, topo maps, acoustic spectrogram and night-red display. |
| **[Mirage](https://github.com/charles-forsyth/mirage)** | Orchestrates AI image, video, voice and music tools into finished videos and audio shows. |
| **[gemini-video-analyzer](https://github.com/UCR-Research-Computing/gemini-video-analyzer)** | Multimodal video analysis of research footage with Gemini. |
| **[rds-cli](https://github.com/UCR-Research-Computing/rds-cli)** | Command-line client for UCR's CephRDS petabyte research storage. |
| **[Atmos](https://github.com/charles-forsyth/atmos)** | Weather intelligence CLI powered by Google Maps Weather API and Gemini (forecasts, alerts, ASCII charts, astronomy). |

Tagged releases are archived on Zenodo with DOIs; the full list is on the [Citable software](https://charles-forsyth.github.io/software/) page, and 12 technical reports (9 with Zenodo DOIs) live under [Field Notes](https://charles-forsyth.github.io/papers/).

Private or internal: **Nexus**, the research relationship knowledge graph and OAuth MCP server Research Computing runs on (943 researchers, 176 cloud projects); the **UCR AI Gateway**, one governed endpoint to Gemini, Claude and open models with per-lab budgets; the **Ursa Major** elastic Slurm cluster on Google Cloud; and a **3D Gaussian Splatting (3DGS)** reconstruction and Cesium 3D Tiles stack on Ursa Major V100 GPUs.

---

## 3D, games and creative builds

| Project | What it does |
| :--- | :--- |
| **[Ironwake](https://github.com/charles-forsyth/ironwake)** | Steampunk naval sailing game in Unreal Engine 5.8 ([showcase](https://charles-forsyth.github.io/ironwake/): 18 web GLBs, 25-sound mixer, live Kelvin wake lab). |
| **[Skyjoust](https://github.com/charles-forsyth/skyjoust)** | Open-source 2.5D aerial jousting game in Godot 4.7 Forward+ ([WebGL 3D showcase and soundboard](https://charles-forsyth.github.io/skyjoust/)). |
| **[Back on the Broomstick](https://github.com/charles-forsyth/backonthebroomstick)** | Jekyll episode archive website ([live site](https://charles-forsyth.github.io/backonthebroomstick/)) alongside an offline-first Android companion app, MCP transcript archive and multitrack audio studio. |

---

## Building with AI since GPT-2

| Year | Work |
| :--- | :--- |
| 2019 | TensorFlow and PyTorch GPU pods for UCR researchers on the National Research Platform ([examples](https://github.com/UCR-Research-Computing/Nautilus-Cluster-Example-Yaml-Files)) |
| 2020 | GPT-2 jobs on NVIDIA RTX 8000 GPUs in the Nautilus cluster; deep learning notebooks for researchers |
| 2022 | Stable Diffusion and Disco Diffusion notebooks for researchers, before ChatGPT launched ([notebooks](https://github.com/UCR-Research-Computing/Useful-Google-Colab-Notebooks)) |
| 2023 | [Ursa Major Ask](https://github.com/UCR-Research-Computing/ursa_major_ask): a GPT-3.5 assistant that writes and runs research code and Slurm scripts |
| 2024 | [uma](https://github.com/UCR-Research-Computing/uma): an LLM in the Linux shell for HPC users |
| 2025 | Multimodal video analysis, multi-agent simulations ([SwarmCLI](https://github.com/charles-forsyth/SwarmCLI), [LLM-Bot_Social_Chat](https://github.com/UCR-Research-Computing/LLM-Bot_Social_Chat)), generative media CLIs ([Veo video](https://github.com/charles-forsyth/generate-veo-video), [Lyria music](https://github.com/charles-forsyth/generate-music), [Gemini TTS](https://github.com/charles-forsyth/generate-tts)) |
| 2026 | MCP servers for HPC, research systems and the National Research Platform; the UCR AI Gateway; Directed Agentic Engineering |

---

## Leadership

- Director of Research Computing, UC Riverside (2023-present); Associate Director (2019-2023)
- Lead Ursa Major, UCR's research partnership with Google Cloud, announced in 2023 as a first-of-its-kind subscription service
- Co-PI, NSF CC* award 2346636 ($498,553): CephRDS, 2.09 PB of research storage on the 100 Gbps Science DMZ, shared with the National Research Platform
- Chair (2022-2024) and Vice Chair (2021-2022), UC Research IT Committee
- UCR Campus Champion, NSF XSEDE and ACCESS; NSF grant reviewer; UCR representative to CaRCC, CASC and ACI-REF
- Before UCR: lead HPC architect for Corning's R&D clusters; my own IT consultancy; electronics technician aboard the USS Lake Champlain

---

## Stack

AI and agents (MCP, Gemini, Claude, open-weight models, Vertex AI) | HPC (Slurm, PBS, MPI, InfiniBand, Lustre, Ceph) | Cloud (Google Cloud, AWS, Kubernetes, Terraform) | Python, Go, Rust, Bash

Sandbox of browser experiments (live hand tracking, RL game agents, an HPC workflow simulator): [lordivxx.github.io](https://lordivxx.github.io/)
