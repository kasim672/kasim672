<h1 align="center">Hi, I'm Kasim Ghanchi 👋</h1>

<p align="center">
  <b>Third-year engineering student and AI/ML engineer.</b><br/>
  I build deep learning systems for satellite, medical and marine imagery, LLM agents that ground every answer in real tools,<br/>
  and full-stack AI products that real people use.
</p>

<p align="center">
  I care about ML that holds up outside the training split: pre-registered hypotheses, spatial cross-validation,<br/>
  calibrated uncertainty and reproducible pipelines, from raw data to deployed app.
</p>

<p align="center">
  <a href="https://kasim-eportfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/kasimghanchi"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:kasimghanchi672@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://x.com/kasimghanchi1"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
  <a href="https://discordapp.com/users/1241621890741829714"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/></a>
</p>

---

### What I work on

- **Earth observation:** Sentinel-2 foundation models, land-cover classification, and multi-year mapping of irrigated farmland.
- **Medical and biological imaging:** label-efficient classification with DINOv2, BiomedCLIP, RETFound and BioCLIP, plus segmentation-based measurement.
- **LLM agents:** local language models that answer through deterministic, provenance-tracked tools instead of guessing numbers.
- **Full-stack AI products:** web apps and integrations that put models in front of real users, including an MCP server for Microsoft Teams.

---

### Machine learning research

| Project | What it does | Status |
|---|---|---|
| **[eurosat-sentinel2](https://github.com/kasim672/eurosat-sentinel2)** | Label efficiency of Sentinel-2 foundation models on EuroSAT: 7 frozen backbones, 168 linear-probe runs on random and spatial splits. With 1% of the labels (163 images) the SSL4EO-S12 ResNet-50 reaches 94.0% test accuracy, against 78.9% for the 13-band ImageNet ResNet-50. | Results |
| **[sentinel2-farm-agent](https://github.com/kasim672/sentinel2-farm-agent)** | A local LLM answers quantitative questions about Sentinel-2 farm imagery by calling deterministic, provenance-tracked geospatial tools; a grounding verifier flags numbers the tools did not produce. 22-question benchmark with two 3B models. | Results |
| **[aljawf-pivot-mapping](https://github.com/kasim672/aljawf-pivot-mapping)** | Center-pivot irrigated fields in Al-Jawf, Saudi Arabia, 2019 to 2025, from Sentinel-2 L2A. Single-date candidate counts vary up to 1.92x within one season, and the detection threshold moves counts more than the 2019 to 2025 change. The results come from the candidate detector; the repository also includes a label-review workflow and U-Net and SegFormer segmentation code on a leakage-free block split. | Results |
| **[fish-species-length](https://github.com/kasim672/fish-species-length)** | Species identification (BioCLIP, DINOv2 and ImageNet encoders, zero- and few-shot) and length measurement (MobileSAM, ArUco markers) on fish catch images. With 5 labelled images per species, BioCLIP features reach 82.4% top-1 accuracy (92.9% with all 1,298 training crops); Gaussian blur at the highest severity costs 48 to 69 accuracy points. | Results |
| **[reef-fish-biomass](https://github.com/kasim672/reef-fish-biomass)** | Reef fish biomass at 1,376 Reef Life Survey sites from satellite, oceanographic and human-pressure covariates, with spatial cross-validation, prediction intervals and area of applicability for Red Sea upscaling. A random forest reaches R² 0.134 under spatial cross-validation, against 0.295 under random folds; an underwater fish detector reaches a test mAP@0.5 of 0.495 on held-out video sequences. | Results |
| **[medical-label-efficiency](https://github.com/kasim672/medical-label-efficiency)** | Label-efficient retinal grading and skin-lesion classification (RetinaMNIST, DermaMNIST) with ImageNet, DINOv2, BiomedCLIP and RETFound encoders, calibration, interpretability and diffusion-based augmentation. | Code, tests and pre-registered protocol |

<sub>Status as of December 2026. Each repository reports only results it has measured.</sub>

---

### Featured projects

| Project | What it does | Built with |
|---|---|---|
| **[MedReach](https://github.com/kasim672/medreach)** · [live](https://medreachforyou.com) | Emergency hospital portal: find nearby hospitals, check emergency availability and services. | JavaScript |
| **[MCP Server for MS Teams](https://github.com/kasim672/mcp-server-msteams)** | Lets AI assistants read and send Microsoft Teams messages through the Model Context Protocol, using standard user sign-in. | TypeScript, MCP |
| **[LanFlux](https://github.com/kasim672/LanFlux)** | Browser-to-browser file sharing over WebRTC with SHA-256 verification and real-time IsolationForest network monitoring. | WebRTC, FastAPI, scikit-learn |
| **[PromisePulse](https://github.com/kasim672/PromisePulse)** · [live](https://promise-pulse-rose.vercel.app/) | E-commerce intelligence and delivery-risk analytics dashboard. | JavaScript |
| **[EuroSAT Land Cover](https://github.com/kasim672/Eurosat)** | Classifies Sentinel-2 satellite images into 10 land-cover classes with CNNs and transfer learning. | PyTorch, CNNs |
| **[PashuNet-AI](https://github.com/kasim672/PashuNet-AI)** | Breed recognition and decision support for Indian cattle and buffaloes, using multi-image, two-stage classification. | Python, deep learning |

---

### Tech stack

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

**Machine learning and data**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-0C55A5?style=flat&logo=scipy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=python&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white)

**Backend, tools and deployment**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2671E5?style=flat&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat&logo=railway&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)

---

### GitHub stats

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=kasim672&theme=highcontrast&hide_border=true&include_all_commits=true&count_private=true&show_icons=true" height="165" alt="GitHub stats"/>
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=kasim672&theme=highcontrast&hide_border=true&layout=compact&langs_count=6" height="165" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=kasim672&theme=highcontrast&hide_border=true" alt="Contribution streak"/>
</p>

---

<p align="center">📫 Open to internships and collaboration on ML and data projects. The fastest way to reach me is <a href="mailto:kasimghanchi672@gmail.com">email</a>.</p>
