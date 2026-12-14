<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" alt="Awesome Over-the-Air Computation" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://img.shields.io/badge/awesome-AirComp-0F766E?style=flat-square&labelColor=111827" alt="Awesome Over-the-Air Computation"></a>
  <a href="#papers"><img src="https://img.shields.io/badge/papers-23-0F766E?style=flat-square&labelColor=111827" alt="Papers"></a>
  <a href="#open-source-repositories"><img src="https://img.shields.io/badge/repos-11-0F766E?style=flat-square&labelColor=111827" alt="Open-Source Repositories"></a>
  <a href="#updates"><img src="https://img.shields.io/badge/updated-2026--12--14-0F766E?style=flat-square&labelColor=111827" alt="Last Updated"></a>
  <a href="https://github.com/selimfirat/awesome-over-the-air-computation/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/selimfirat/awesome-over-the-air-computation/ci.yml?branch=main&label=checks&style=flat-square&color=0F766E&labelColor=111827" alt="Repo Integrity Checks"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-0F766E?style=flat-square&labelColor=111827" alt="License: CC0-1.0"></a>
</p>

Curated list of papers, benchmarks, and repositories on **AirComp**.

## Contents

- [Papers](#papers)
  - [Over-the-Air Edge Inference & Privacy](#over-the-air-edge-inference-privacy) (4)
  - [Over-the-Air Federated Learning (AirFL)](#over-the-air-federated-learning-airfl) (11)
  - [Power Control, MIMO, RIS & Scaling Laws](#power-control-mimo-ris-scaling-laws) (8)
- [Open-Source Repositories](#open-source-repositories) (11)
  - [Paper Implementations](#paper-implementations)
  - [Simulation Toolkits](#simulation-toolkits)
- [Datasets & Benchmarks](#datasets--benchmarks) (3)
- [Scope and Inclusion Criteria](#scope-and-inclusion-criteria)
- [FAQ](#faq)
- [Related Lists](#related-lists)
- [Data Files & AI Agents](#data-files--ai-agents)
- [Updates](#updates)
- [Contributing](#contributing)

## Papers

### Over-the-Air Edge Inference & Privacy

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Spectrum Breathing: Protecting Over-the-Air Federated Learning Against Interference**](https://doi.org/10.1109/twc.2024.3368197) | IEEE TWC | Adapts subcarrier allocation dynamically to defend analog over-the-air federated aggregation against adversarial jamming and interference. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2024.3368197) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2305.05933) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2305.05933) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/41-0F766E?style=flat-square" alt="41"></a> |
| [**Over-the-Air Ensemble Inference with Model Privacy**](https://doi.org/10.1109/isit50566.2022.9834591) | IEEE ISIT | Aggregates ensemble predictions from multiple wireless edge devices over the air while concealing individual model outputs. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/isit50566.2022.9834591) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2202.03129) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2202.03129) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/selimfirat/oac-based-private-ensembles) | <a><img src="https://img.shields.io/badge/2022-111827?style=flat-square" alt="2022"></a> | <a><img src="https://img.shields.io/badge/38-0F766E?style=flat-square" alt="38"></a> |
| [**Byzantine-Resilient Over-the-Air Federated Learning Under Zero-Trust Architecture**](https://doi.org/10.1109/jsac.2025.3560046) | IEEE JSAC | Combines physical-layer authentication with robust analog aggregation to mitigate Byzantine poisoning attacks in over-the-air federated learning. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2025.3560046) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2503.18284) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2503.18284) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/23-0F766E?style=flat-square" alt="23"></a> |
| [**Private Collaborative Edge Inference via Over-the-Air Computation**](https://doi.org/10.1109/tmlcn.2025.3526551) | IEEE TMLCN | Enables collaborative multi-device edge inference over a shared wireless channel while protecting device models and inputs via over-the-air superposition. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tmlcn.2025.3526551) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2407.21151) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2407.21151) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ipc-lab/collaborative-inference-oac) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/23-0F766E?style=flat-square" alt="23"></a> |

### Over-the-Air Federated Learning (AirFL)

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Federated Learning via Over-the-Air Computation**](https://doi.org/10.1109/twc.2019.2961673) | IEEE TWC | Formulates joint device selection and receive beamforming for fast global model aggregation via over-the-air computation. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2019.2961673) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1812.11750) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1812.11750) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/1.3k-0F766E?style=flat-square" alt="1.3k"></a> |
| [**Broadband Analog Aggregation for Low-Latency Federated Edge Learning**](https://doi.org/10.1109/twc.2019.2946245) | IEEE TWC | Introduces broadband analog aggregation across OFDM subcarriers with truncated channel inversion to cut federated edge learning latency. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2019.2946245) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1812.11494) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1812.11494) | <a><img src="https://img.shields.io/badge/2019-111827?style=flat-square" alt="2019"></a> | <a><img src="https://img.shields.io/badge/934-0F766E?style=flat-square" alt="934"></a> |
| [**Massive Digital Over-the-Air Computation for Communication-Efficient Federated Edge Learning**](https://doi.org/10.1109/jsac.2024.3431572) | IEEE JSAC | Code for Massive Digital Over-the-Air Computation for Communication-Efficient Federated Edge Learning. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2024.3431572) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2405.15969) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2405.15969) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/liqiao19/MD-AirComp) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/83-0F766E?style=flat-square" alt="83"></a> |
| [**Over-the-air federated learning: Status quo, open challenges, and future directions**](https://doi.org/10.1016/j.fmre.2024.01.011) | Fundamental Research | Reviews convergence analysis, channel fading mitigation, and privacy trade-offs in analog over-the-air federated learning systems. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1016/j.fmre.2024.01.011) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2307.00974) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2307.00974) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/74-0F766E?style=flat-square" alt="74"></a> |
| [**Edge Federated Learning via Unit-Modulus Over-The-Air Computation**](https://doi.org/10.1109/tcomm.2022.3153488) | IEEE TCOM | Uses unit-modulus wireless transmission and phase alignment to aggregate federated gradients without channel amplitude inversion. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tcomm.2022.3153488) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2101.12051) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2101.12051) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/SIAT-INVS/CarlaFLCAV) | <a><img src="https://img.shields.io/badge/2022-111827?style=flat-square" alt="2022"></a> | <a><img src="https://img.shields.io/badge/70-0F766E?style=flat-square" alt="70"></a> |
| [**Integrated Sensing, Communication, and Computation for Over-the-Air Federated Edge Learning**](https://doi.org/10.1109/twc.2025.3598997) | IEEE TWC | Jointly optimizes radar sensing waveforms and analog over-the-air gradient aggregation beams for dual-functional federated edge learning. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2025.3598997) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2508.15185) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2508.15185) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/alipourkarimi/ISAC_LLM) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/64-0F766E?style=flat-square" alt="64"></a> |
| [**Integrated Sensing, Communication, and Computation for Over-the-Air Federated Edge Learning**](https://doi.org/10.1109/twc.2025.3598997) | IEEE TWC | Code for Integrated Sensing, Communication, and Computation in Over-the-Air Federated Edge Learning. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2025.3598997) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/Sijing129/ISCC-FL) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/64-0F766E?style=flat-square" alt="64"></a> |
| [**Federated Learning via Over-the-Air Computation With Statistical Channel State Information**](https://doi.org/10.1109/twc.2022.3175887) | IEEE TWC | Optimizes AirComp federated learning using only statistical CSI to lower channel estimation overhead. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2022.3175887) | <a><img src="https://img.shields.io/badge/2022-111827?style=flat-square" alt="2022"></a> | <a><img src="https://img.shields.io/badge/52-0F766E?style=flat-square" alt="52"></a> |
| [**Scalable Hierarchical Over-the-Air Federated Learning**](https://doi.org/10.1109/twc.2024.3350923) | IEEE TWC | Organizes edge devices into multi-tier clusters that perform local over-the-air aggregation before relaying updates to a cloud server. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2024.3350923) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2211.16162) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2211.16162) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/40-0F766E?style=flat-square" alt="40"></a> |
| [**Byzantine-Resilient Federated Machine Learning via Over-the-Air Computation**](https://doi.org/10.1109/iccworkshops50388.2021.9473694) | IEEE ICC WKSHPS | Official code for Byzantine-Resilient Federated Machine Learning via Over-the-Air Computation. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/iccworkshops50388.2021.9473694) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2105.10883) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2105.10883) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/goldenBill/Byzantine_AirComp) | <a><img src="https://img.shields.io/badge/2021-111827?style=flat-square" alt="2021"></a> | <a><img src="https://img.shields.io/badge/32-0F766E?style=flat-square" alt="32"></a> |
| [**Federated Edge Learning with Misaligned Over-The-Air Computation**](https://doi.org/10.1109/spawc51858.2021.9593155) | IEEE SPAWC | Official code for Federated Edge Learning with Misaligned Over-The-Air Computation. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/spawc51858.2021.9593155) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2102.13604) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2102.13604) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/hku-icl/MisAlignedOAC) | <a><img src="https://img.shields.io/badge/2021-111827?style=flat-square" alt="2021"></a> | <a><img src="https://img.shields.io/badge/19-0F766E?style=flat-square" alt="19"></a> |

### Power Control, MIMO, RIS & Scaling Laws

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**MIMO Over-the-Air Computation for High-Mobility Multimodal Sensing**](https://doi.org/10.1109/jiot.2018.2871070) | IEEE IoTJ | Designs spatial MIMO beamforming and equalization for simultaneous multimodal sensor fusion over the air. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jiot.2018.2871070) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1803.11129) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1803.11129) | <a><img src="https://img.shields.io/badge/2018-111827?style=flat-square" alt="2018"></a> | <a><img src="https://img.shields.io/badge/309-0F766E?style=flat-square" alt="309"></a> |
| [**Optimized Power Control for Over-the-Air Computation in Fading Channels**](https://doi.org/10.1109/twc.2020.3012287) | IEEE TWC | Derives optimal transmit power control and receive scaling policies minimizing AirComp mean-squared error under fading. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2020.3012287) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1906.06858) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1906.06858) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/296-0F766E?style=flat-square" alt="296"></a> |
| [**Over-the-Air Computation Systems: Optimization, Analysis and Scaling Laws**](https://doi.org/10.1109/twc.2020.2993703) | IEEE TWC | Analyzes computation MSE optimization and asymptotic device-scaling laws for wireless over-the-air computation systems. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2020.2993703) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1909.00329) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1909.00329) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/293-0F766E?style=flat-square" alt="293"></a> |
| [**A Survey on Over-the-Air Computation**](https://doi.org/10.1109/comst.2023.3264649) | IEEE COMST | Surveys waveform superposition theory, synchronization protocols, transceiver designs, and edge AI applications for over-the-air computation. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/comst.2023.3264649) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2210.11350) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2210.11350) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/249-0F766E?style=flat-square" alt="249"></a> |
| [**Combating Interference for Over-the-Air Federated Learning: A Statistical Approach via RIS**](https://doi.org/10.1109/tsp.2025.3536023) | IEEE TSP | Uses reconfigurable intelligent surfaces with statistical channel knowledge to suppress interference in over-the-air federated learning. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tsp.2025.3536023) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2501.16081) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2501.16081) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/75-0F766E?style=flat-square" alt="75"></a> |
| [**IRS Assisted Federated Learning: A Broadband Over-the-Air Aggregation Approach**](https://doi.org/10.1109/twc.2023.3313968) | IEEE TWC | Jointly optimizes intelligent reflecting surface phase shifts and broadband power allocation to reduce aggregation MSE in AirFL. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2023.3313968) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2310.07405) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2310.07405) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/45-0F766E?style=flat-square" alt="45"></a> |
| [**Joint Antenna Selection and Beamforming for Massive MIMO-Enabled Over-the-Air Federated Learning**](https://doi.org/10.1109/twc.2024.3352504) | IEEE TWC | Combines receive antenna selection with beamforming design to reduce hardware overhead and aggregation error in massive MIMO AirFL. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2024.3352504) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2305.17022) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2305.17022) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/40-0F766E?style=flat-square" alt="40"></a> |
| [**Digital Over-the-Air Computation: Achieving High Reliability via Bit-Slicing**](https://doi.org/10.1109/twc.2025.3540455) | IEEE TWC | Decomposes quantized local values into bit slices transmitted over orthogonal digital constellations to improve AirComp reliability. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2025.3540455) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2404.07121) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2404.07121) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/35-0F766E?style=flat-square" alt="35"></a> |

## Open-Source Repositories

Official paper implementations and core open-source libraries ordered by GitHub stars within each subsection.

### Paper Implementations

| Repository | Paper | Focus | Stars |
| :--- | :--- | :--- | :---: |
| [**SIAT-INVS/CarlaFLCAV**](https://github.com/SIAT-INVS/CarlaFLCAV) | [UM-AirFL](https://doi.org/10.1109/tcomm.2022.3153488) | Uses unit-modulus wireless transmission and phase alignment to aggregate federated gradients without channel amplitude inversion. | <a><img src="https://img.shields.io/badge/%E2%98%85-180-0F766E?style=flat-square&labelColor=111827" alt="★ 180"></a> |
| [**Sijing129/ISCC-FL**](https://github.com/Sijing129/ISCC-FL) | [ISCC-FL](https://doi.org/10.1109/twc.2025.3598997) | Code for Integrated Sensing, Communication, and Computation in Over-the-Air Federated Edge Learning. | <a><img src="https://img.shields.io/badge/%E2%98%85-40-0F766E?style=flat-square&labelColor=111827" alt="★ 40"></a> |
| [**hku-icl/MisAlignedOAC**](https://github.com/hku-icl/MisAlignedOAC) | [MisAlignedOAC](https://doi.org/10.1109/spawc51858.2021.9593155) | Official code for Federated Edge Learning with Misaligned Over-The-Air Computation. | <a><img src="https://img.shields.io/badge/%E2%98%85-28-0F766E?style=flat-square&labelColor=111827" alt="★ 28"></a> |
| [**goldenBill/Byzantine_AirComp**](https://github.com/goldenBill/Byzantine_AirComp) | [Byzantine_AirComp](https://doi.org/10.1109/iccworkshops50388.2021.9473694) | Official code for Byzantine-Resilient Federated Machine Learning via Over-the-Air Computation. | <a><img src="https://img.shields.io/badge/%E2%98%85-26-0F766E?style=flat-square&labelColor=111827" alt="★ 26"></a> |
| [**liqiao19/MD-AirComp**](https://github.com/liqiao19/MD-AirComp) | [MD-AirComp](https://doi.org/10.1109/jsac.2024.3431572) | Code for Massive Digital Over-the-Air Computation for Communication-Efficient Federated Edge Learning. | <a><img src="https://img.shields.io/badge/%E2%98%85-25-0F766E?style=flat-square&labelColor=111827" alt="★ 25"></a> |
| [**ipc-lab/collaborative-inference-oac**](https://github.com/ipc-lab/collaborative-inference-oac) | [Private-AirComp-Inference](https://doi.org/10.1109/tmlcn.2025.3526551) | Official code for Private Collaborative Edge Inference via Over-the-Air Computation (IEEE TMLCN 2025). | <a><img src="https://img.shields.io/badge/%E2%98%85-7-0F766E?style=flat-square&labelColor=111827" alt="★ 7"></a> |
| [**selimfirat/oac-based-private-ensembles**](https://github.com/selimfirat/oac-based-private-ensembles) | [AirComp-Ensemble](https://doi.org/10.1109/isit50566.2022.9834591) | Official source code for Over-the-Air Ensemble Inference with Model Privacy (IEEE ISIT 2022). | <a><img src="https://img.shields.io/badge/%E2%98%85-3-0F766E?style=flat-square&labelColor=111827" alt="★ 3"></a> |
| [**alipourkarimi/ISAC_LLM**](https://github.com/alipourkarimi/ISAC_LLM) | [ISCC-AirFL](https://doi.org/10.1109/twc.2025.3598997) | Jointly optimizes radar sensing waveforms and analog over-the-air gradient aggregation beams for dual-functional federated edge learning. | <a><img src="https://img.shields.io/badge/%E2%98%85-2-0F766E?style=flat-square&labelColor=111827" alt="★ 2"></a> |

### Simulation Toolkits

| Repository | Description | Stars |
| :--- | :--- | :---: |
| [**NVlabs/sionna**](https://github.com/NVlabs/sionna) | GPU-accelerated open-source library for physical-layer wireless communication research. | <a><img src="https://img.shields.io/badge/%E2%98%85-1.8k-0F766E?style=flat-square&labelColor=111827" alt="★ 1.8k"></a> |
| [**ipc-lab/kaira**](https://github.com/ipc-lab/kaira) | PyTorch-based toolkit for simulating wireless channels and physical-layer machine learning systems. | <a><img src="https://img.shields.io/badge/%E2%98%85-63-0F766E?style=flat-square&labelColor=111827" alt="★ 63"></a> |
| [**henrikhellstrom93/CoMAC-FL**](https://github.com/henrikhellstrom93/CoMAC-FL) | Simulation code for Federated Learning with Over-the-Air Computation. | <a><img src="https://img.shields.io/badge/%E2%98%85-11-0F766E?style=flat-square&labelColor=111827" alt="★ 11"></a> |

## Datasets & Benchmarks

| Benchmark | Type | Focus |
| :--- | :--- | :--- |
| [**DeepMIMO**](https://www.deepmimo.net/) | Wireless Channel Dataset | Ray-tracing MIMO and millimeter-wave channel dataset used to evaluate beamforming, RIS, and AirComp transceiver designs. |
| [**LEAF Federated Benchmark**](https://github.com/TalwalkarLab/leaf) | Federated Learning Benchmark | Non-IID federated datasets (FEMNIST, Shakespeare, CelebA) widely used to evaluate over-the-air federated learning convergence. |
| [**Flower**](https://github.com/flwrlabs/flower) | Federated Simulation Framework | Scalable federated learning simulation testbed used as a baseline for communication-efficient and over-the-air aggregation studies. |

## Scope and Inclusion Criteria

Included entries directly study at least one of the following areas:
- Over-the-air computation (AirComp) exploiting wireless waveform superposition for distributed function computation
- Over-the-air federated learning, analog aggregation, and Byzantine-resilient or misaligned AirFL
- Collaborative edge inference, ensemble inference, and physical-layer privacy via AirComp
- Power control, MIMO beamforming, RIS assistance, and scaling laws for AirComp systems

General edge AI or federated learning papers using purely orthogonal digital communication without over-the-air waveform superposition are excluded.

## FAQ

**What is Over-the-Air Computation (AirComp)?**  
AirComp exploits the waveform superposition property of wireless multiple-access channels to compute nomographic functions such as sums or averages directly in the air, reducing communication latency.

**How is AirComp used in edge inference and federated learning?**  
In federated learning, devices transmit model updates simultaneously for analog aggregation; in collaborative edge inference, devices superpose logits or feature representations over the air while preserving model or data privacy.

**Where can AI agents and scripts access machine-readable data?**  
Use llms.txt for an agent index, llms-full.txt for a single-file badge-free Markdown digest, catalog.jsonld for Schema.org linked data, papers.json and repos.json for JSON arrays, or papers.bib for BibTeX.

## Related Lists

- [**Awesome DeepJSCC**](https://github.com/selimfirat/awesome-deep-jscc): Curated research papers, benchmarks, and open-source repositories on Deep Joint Source-Channel Coding and semantic communications.
- [**Awesome Neural Channel Coding**](https://github.com/selimfirat/awesome-neural-channel-coding): Curated research papers, benchmarks, and open-source repositories on neural and transformer error-correcting codes.

## Data Files & AI Agents

- [`llms.txt`](./llms.txt): Concise index following the `llmstxt.org` specification for AI agents and RAG pipelines.
- [`llms-full.txt`](./llms-full.txt): Complete, badge-free single-file Markdown digest of every paper, repository, benchmark, and FAQ.
- [`catalog.jsonld`](./catalog.jsonld): Schema.org JSON-LD graph (`Dataset`, `ScholarlyArticle`, `SoftwareSourceCode`, `FAQPage`).
- [`papers.json`](./papers.json): Machine-readable metadata for all papers (title, authors, year, OpenAlex citation count, venue, arXiv ID, DOI, code URL, category, and summary).
- [`repos.json`](./repos.json): Machine-readable metadata for all open-source repositories (slug, URL, GitHub star count, category, and description).
- [`papers.bib`](./papers.bib): BibTeX entries ready for LaTeX, Zotero, or JabRef.
- [`feed.xml`](./feed.xml): Atom 1.0 feed of newly added papers for RSS readers and Zotero.

## Updates

Citation counts (OpenAlex), repository star counts (GitHub), and newly published implementations are refreshed automatically on a recurring schedule, with structural and link integrity verified via `scripts/validate_catalog.py`.

## Contributing

To suggest a missing paper, implementation, or correction, open an issue or pull request following [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

This repository is dedicated to the public domain under [CC0 1.0 Universal](./LICENSE).
