# Seongdo Kim

**M.S./Ph.D. Researcher in Electrical & Electronic Engineering @ Yonsei University (MMAI Lab)**  
Seoul, South Korea | [sdokim07@yonsei.ac.kr](mailto:sdokim07@yonsei.ac.kr)

I build **AI agent and LLM orchestration systems** (adaptive multi-agent workflows, model routing, and automated coding harnesses), **edge and LLM serving infrastructure**, **robotics / vision-language-action (VLA) pipelines**, and **generative 3D vision** models.

---

## Focus Areas

- **AI Agent & LLM Orchestration**: Adaptive multi-stage workflows, programmatic model routing, tool-use harnesses, and automated verification loops.
- **Edge & LLM Systems**: High-throughput LLM serving (vLLM, SGLang), quantized inference on edge GPUs, and hardware-aware model execution.
- **Physical AI & Robotics (VLA)**: Real-time edge VLA policies, ROS 2 perception/control integration, and sensor fusion on embedded platforms.
- **Generative 3D Vision & Diffusion/Flow Models**: Flow matching guidance, 3D reconstruction, and generative model watermarking.

---

## Open-Source Contributions

- **[open-edge-platform/anomalib](https://github.com/open-edge-platform/anomalib) ([PR #4029](https://github.com/open-edge-platform/anomalib/pull/4029))**: Fixed `AnomalyScoreDistribution.reset()` state leakage across evaluation epochs by clearing accumulated score, anomaly-map, and label buffers alongside `torchmetrics` state tensors, with unit test coverage.

---

## Selected Publications & Patents

### Publications
- **REVIVE 3D** - *CVPR 2026 (Main Conference)*, 3rd Author
- **Scaled Momentum Guidance for Flow Models** - *CVPR 2025 Workshop*, Co-1st Author
- **REVIVE3D** - *ICCV 2025 Workshop*, 3rd Author

### Patents
- **KR Patent Application 10-2025-0199092** - Phase-quantization-based watermarking for diffusion generative models
- **KR Patent Application 10-2025-0199094** - Exponential moving average (EMA) guidance rectification for generative flow/diffusion models

---

## Selected Systems & AI Projects

- **AI Systems Challenge: LLM Serving Optimization**  
  Designed and benchmarked high-throughput LLM serving pipelines using vLLM and SGLang with CUDA graph tuning and reproducible Docker evaluation harnesses on NVIDIA A100 GPUs.
- **Edge VLA Autonomous RC Car (Jetson Orin Nano 8GB)**  
  Built an end-to-end language-instructed parking stack combining ROS 2, 2D LiDAR, Intel RealSense D435, VIO/SLAM, and quantized vision-language-action models under strict 8GB edge memory budgets.
- **INT8 NPU FPGA Core**  
  Implemented a custom INT8 neural processing unit in RTL/Vivado targeting FPGA deployment, incorporating hardware checksum-based error detection and correction.
- **[ad-paper-atlas](https://github.com/Seon177298/ad-paper-atlas)** ([Live Atlas](https://seon177298.github.io/ad-paper-atlas/))  
  Public, source-backed methodology atlas and comparison genealogy mapping 104 computer-vision anomaly detection papers.

---

## Tech Stack

- **Languages**: Python, C/C++, Verilog/SystemVerilog, Bash, SQL
- **AI / ML & Serving**: PyTorch, vLLM, SGLang, Hugging Face Diffusers/Transformers, PydanticAI, TensorRT
- **Robotics & Edge**: ROS 2, NVIDIA Jetson (Orin Nano), OpenCV, CUDA, Vivado FPGA
- **Infrastructure**: Docker, Linux, Git, GitHub Actions

---

## Contact

- **Email**: [sdokim07@yonsei.ac.kr](mailto:sdokim07@yonsei.ac.kr)
- **Affiliation**: Multimedia & Artificial Intelligence (MMAI) Lab, Yonsei University
