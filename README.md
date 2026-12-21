<h1 align="center">Menyhárt Tamás</h1>

<p align="center">
  I like C++, CUDA and self-hosting.<br>
  At the University of Debrecen I work on AI reconstruction for the ePIC LFHCal calorimeter of the Electron-Ion Collider.
</p>

<p align="center">
  <img alt="C++20/23" src="https://img.shields.io/static/v1?label=C%2B%2B&message=20%20%2F%2023&color=00599C&logo=cplusplus&logoColor=white">
  <img alt="CUDA" src="https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white">
  <img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-337AB7">
  <img alt="Geant4" src="https://img.shields.io/badge/Geant4-0B5394">
  <img alt="Apptainer" src="https://img.shields.io/badge/Apptainer-1D355F">
  <img alt="Vulkan" src="https://img.shields.io/badge/Vulkan-AC162C?logo=vulkan&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black">
</p>

## 🔬 Now: AI for the ePIC LFHCal calorimeter

Neural networks, GPU boosted trees and analytic shower-shape formulas for the forward hadronic calorimeter (LFHCal) of the
ePIC experiment, and a study of its 60 → 13-channel readout. The team's tasks and results are tracked in
[particle](https://github.com/EgyipTomi425/particle).

> **AI4EIC 2026**, Duke University, 16 December 2026: our talk *"AI-Enhanced Readout and Real-Time Calorimeter
> Reconstruction for the EIC"* (speaker: N. Novitzky, ORNL) ·
> [recording](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/AI4EIC_2026_talk_recording_2026-12-16.mp4) ·
> [slides](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/CalorimeterAIDukeNovitzky_v6.pptx) ·
> [article page](https://github.com/EgyipTomi425/particle/tree/master/articles/01_ePIC_LFHCal_AI_Reconstruction/2026/AI4EIC_2026)

- ⚡ **2–15 µs per shower**: the momentum and angle networks on one H200 after the inference optimisation (25–123 µs
  per pair for the two-shower segmentation) · [models-particle `v4_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v4_2026_12)
- 🎯 **21.4 % → 4.3 %**: shower-energy error of two proton showers sharing a tower, old 3D network → x–y network on the
  13-channel hw#1 readout (15,000 test pairs) · [models-particle `v2_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v2_2026_12)
- 📐 **76–97 % of the network's gain**: analytic shower-shape formulas, with 6–38× fewer parameters than the network
  · [shape-form-particle](https://github.com/EgyipTomi425/shape-form-particle)
- 🌲 **~12 ns per shower**: boosted trees on one H200 (up to 84.6 M rows/s), bit-identical to XGBoost's GPU predictor
  · [Echter_XGBoost](https://github.com/EgyipTomi425/Echter_XGBoost)

## 🧰 Projects

#### ePIC LFHCal calorimeter AI

| Repository | What it is | Release |
|---|---|---|
| [particle](https://github.com/EgyipTomi425/particle) | shared issue tracker of the LFHCal AI work: tasks, results, discussion and the article pages | |
| [models-particle](https://github.com/EgyipTomi425/models-particle) | calorimeter networks: two-shower segmentation, momentum and incidence angle, Grad-CAM/Shap-CAM explanations, symbolic distillation; the 60 → 13-channel readout study | [![release](https://img.shields.io/github/v/release/EgyipTomi425/models-particle?label=&color=2e7d32)](https://github.com/EgyipTomi425/models-particle/releases/latest) |
| [shape-form-particle](https://github.com/EgyipTomi425/shape-form-particle) | analytic 3D shower-shape formulas (electron, muon, pion, proton), fitted directly to the simulation | [![release](https://img.shields.io/github/v/release/EgyipTomi425/shape-form-particle?label=&color=2e7d32)](https://github.com/EgyipTomi425/shape-form-particle/releases/latest) |
| [Echter_XGBoost](https://github.com/EgyipTomi425/Echter_XGBoost) | CUDA XGBoost regression inference library with C++20 modules and cuDF | [![release](https://img.shields.io/github/v/release/EgyipTomi425/Echter_XGBoost?label=&color=2e7d32)](https://github.com/EgyipTomi425/Echter_XGBoost/releases/latest) |
| [geant4](https://github.com/EgyipTomi425/geant4) | reproducible EIC Geant4 simulation runner in a portable Singularity/Apptainer image | [![release](https://img.shields.io/github/v/release/EgyipTomi425/geant4?label=&color=2e7d32)](https://github.com/EgyipTomi425/geant4/releases/latest) |

#### More research

| Repository | What it is |
|---|---|
| [EchteAI](https://github.com/EgyipTomi425/EchteAI) | PEP-AI: validation of quantized perception models for energy-efficient intelligent transportation (manuscript and code) |

#### GPU and numerics

| Repository | What it is |
|---|---|
| [statistics](https://github.com/EgyipTomi425/statistics) | numerically stable online and parallel higher-order moments on the GPU (Pébay's formulas), CUDA |
| [mafia-reborn-loadout-optimizer](https://github.com/EgyipTomi425/mafia-reborn-loadout-optimizer) | reproducible C++/CUDA optimisation of Mafia Reborn combat inventories, with mathematical derivations and independently verified results |
| [CUDA_raycaster_separate_compile_example](https://github.com/EgyipTomi425/CUDA_raycaster_separate_compile_example) | example layout of a CUDA project: a volume raycaster with a CUDA kernel and Vulkan rendering |

#### C++ systems

| Repository | What it is |
|---|---|
| [EchterWachter](https://github.com/EgyipTomi425/EchterWachter) | modular Discord bot built with C++ modules; its modules: [custom](https://github.com/EgyipTomi425/custom) (template for new modules), [util](https://github.com/EgyipTomi425/util) (bundles the bot's statistics and voice modules), [voice](https://github.com/EgyipTomi425/voice) (queued local Piper/espeak-ng speech) |
| [Echter_Websockets](https://github.com/EgyipTomi425/Echter_Websockets) | Linux-first C++23 WebSocket client with non-blocking I/O |
