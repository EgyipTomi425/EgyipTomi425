<h1 align="center">Menyhárt Tamás</h1>

<p align="center">
  <b>C++ · CUDA · machine learning for particle physics</b><br>
  AI reconstruction for the ePIC LFHCal calorimeter of the Electron-Ion Collider · University of Debrecen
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

## 🔬 Research

**ePIC LFHCal calorimeter.** Neural networks, GPU boosted trees and analytic shower-shape formulas that
reconstruct particle showers in the forward hadronic calorimeter of the ePIC experiment, and a study of its 60 → 13-channel
readout. It is team work, tracked in [particle](https://github.com/EgyipTomi425/particle). We presented it at
**AI4EIC 2026** (Duke University, 16 December 2026) in the talk *"AI-Enhanced Readout and Real-Time Calorimeter
Reconstruction for the EIC"*, given by N. Novitzky (ORNL).

<p align="center">
  <a href="https://github.com/EgyipTomi425/particle/tree/master/articles/01_ePIC_LFHCal_AI_Reconstruction/2026/AI4EIC_2026"><img alt="AI4EIC 2026 article page" src="https://img.shields.io/badge/AI4EIC_2026-article_page-0b5394"></a>
  <a href="https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/AI4EIC_2026_talk_recording_2026-12-16.mp4"><img alt="talk recording (MP4, 19 min)" src="https://img.shields.io/badge/talk-recording_%28MP4,_19_min%29-c0392b"></a>
  <a href="https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/CalorimeterAIDukeNovitzky_v6.pptx"><img alt="slides (PPTX)" src="https://img.shields.io/badge/slides-PPTX-d35400"></a>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ 2–15 µs</h3>
      per shower: the momentum and angle networks on one H200; 25–123 µs per pair for the two-shower segmentation<br>
      <sub><a href="https://github.com/EgyipTomi425/models-particle/releases/tag/v4_2026_12">models-particle <code>v4_2026_12</code></a></sub>
    </td>
    <td width="50%" valign="top">
      <h3>🎯 21.4 % → 4.3 %</h3>
      shower-energy error of two proton showers sharing a tower: old 3D network → x–y network (13-channel hw#1 readout,
      15,000 test pairs)<br>
      <sub><a href="https://github.com/EgyipTomi425/models-particle/releases/tag/v2_2026_12">models-particle <code>v2_2026_12</code></a></sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📐 76–97 %</h3>
      of the network's gain, recovered by analytic shower-shape formulas (each term a physical process) with 6–38× fewer
      parameters<br>
      <sub><a href="https://github.com/EgyipTomi425/shape-form-particle/releases/tag/v2_2026_12">shape-form-particle <code>v2_2026_12</code></a></sub>
    </td>
    <td width="50%" valign="top">
      <h3>🌲 ~12 ns</h3>
      per shower: boosted trees on one H200 (84.6 M rows/s), bit-identical to XGBoost's GPU predictor and 2.5–2.9× faster
      than its C API<br>
      <sub><a href="https://github.com/EgyipTomi425/Echter_XGBoost/releases/tag/v1_2026_11">Echter_XGBoost <code>v1_2026_11</code></a></sub>
    </td>
  </tr>
</table>

**PEP-AI: validated quantization for energy-efficient perception** ([EchteAI](https://github.com/EgyipTomi425/EchteAI)).
Post-training quantized networks are validated at the activation level, not only by their output accuracy; a static
analysis tool tells from the FP32 parameters alone how much noise INT8, FP8 and FP16 inject into any PyTorch model. The
repository holds the journal manuscript (with A. Hajdu and R. Lakatos), an extension of the CITDS 2026 paper, and the
pipeline behind every number.

## 🧰 Projects

**Research software**
- [models-particle](https://github.com/EgyipTomi425/models-particle) [![release](https://img.shields.io/github/v/release/EgyipTomi425/models-particle?label=&color=2e7d32)](https://github.com/EgyipTomi425/models-particle/releases/latest)
  – calorimeter networks: two-shower segmentation, momentum and incidence angle, Grad-CAM/Shap-CAM explanations, the
  60 → 13-channel readout study
- [shape-form-particle](https://github.com/EgyipTomi425/shape-form-particle) [![release](https://img.shields.io/github/v/release/EgyipTomi425/shape-form-particle?label=&color=2e7d32)](https://github.com/EgyipTomi425/shape-form-particle/releases/latest)
  – analytic 3D shower-shape formulas (electron, muon, pion, proton), fitted directly to the simulation
- [Echter_XGBoost](https://github.com/EgyipTomi425/Echter_XGBoost) [![release](https://img.shields.io/github/v/release/EgyipTomi425/Echter_XGBoost?label=&color=2e7d32)](https://github.com/EgyipTomi425/Echter_XGBoost/releases/latest)
  – CUDA XGBoost regression inference with C++20 modules and cuDF
- [geant4](https://github.com/EgyipTomi425/geant4) [![release](https://img.shields.io/github/v/release/EgyipTomi425/geant4?label=&color=2e7d32)](https://github.com/EgyipTomi425/geant4/releases/latest)
  – reproducible EIC Geant4 simulation runner in a portable Apptainer image

**C++ and GPU**
- [EchterWachter](https://github.com/EgyipTomi425/EchterWachter) – modular Discord bot built from independent C++23
  modules on D++; its modules include [voice](https://github.com/EgyipTomi425/voice) (local Piper/espeak-ng speech),
  [util](https://github.com/EgyipTomi425/util) and the template [custom](https://github.com/EgyipTomi425/custom)
- [Echter_Websockets](https://github.com/EgyipTomi425/Echter_Websockets) – Linux-first C++23 WebSocket client on
  `io_uring`, with non-blocking TLS and bounded memory
- [statistics](https://github.com/EgyipTomi425/statistics) – numerically stable online and parallel higher-order moments
  on the GPU (Pébay's formulas)
- [mafia-reborn-loadout-optimizer](https://github.com/EgyipTomi425/mafia-reborn-loadout-optimizer) – reproducible
  C++/CUDA study of Mafia Reborn combat inventories
- [CUDA_raycaster_separate_compile_example](https://github.com/EgyipTomi425/CUDA_raycaster_separate_compile_example) –
  CUDA volume raycaster with Vulkan display, as a project layout for separate compilation
