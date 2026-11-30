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

| Project | What it does | Built with |
|---|---|---|
| **Sentinel-2 Foundation Models on EuroSAT** | Compares 7 frozen backbones across 168 linear-probe runs on random and spatial splits. A self-supervised SSL4EO ResNet-50 reaches **94.0% accuracy with only 1% of the labels** (163 images), matching an ImageNet model trained on all 16,200. | PyTorch, TorchGeo, timm |
| **Sentinel-2 Farm QA Agent** | A local LLM answers quantitative questions about farm imagery by calling six deterministic, provenance-tracked geospatial tools. A numeric grounding verifier rejects any number the tools did not produce. | Qwen2.5, LLM tool calling, Sentinel-2 |
| **Al-Jawf Center-Pivot Mapping** | Detects and tracks center-pivot irrigated fields in Saudi Arabia from 2019 to 2025, with within-season variability, threshold-sensitivity analysis and field trajectories across seven years. | Sentinel-2 L2A, U-Net, SegFormer |
| **Medical Imaging Foundation Models** | Label-efficient retinal grading and skin-lesion classification comparing ImageNet, DINOv2, BiomedCLIP and RETFound encoders, with calibration, Grad-CAM faithfulness tests and diffusion-based augmentation. | PyTorch, ViT, DDPM |
| **Reef Fish Biomass Upscaling** | Predicts reef fish biomass from satellite and oceanographic data with spatial cross-validation and conformal prediction intervals for Red Sea upscaling, plus a Faster R-CNN underwater fish detector. | scikit-learn, Faster R-CNN, MODIS |
| **Fish Catch Species and Length** | Few-shot species identification with BioCLIP and DINOv2 features, and length estimation in centimetres with MobileSAM and ArUco markers, stress-tested under 8 image perturbations. | BioCLIP, MobileSAM, OpenCV |

<sub>These research repositories are private while the work is in progress. Code and write-ups are available on request.</sub>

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
