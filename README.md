<p align="center">
  <img src="assets/banner.svg" width="100%" alt="hi, I'm Syahri Banun: computer vision, medical imaging, diffusion models" />
</p>

<p align="center">
  <img src="assets/typing.svg" width="100%" alt="training diffusion models on chest X-rays" />
</p>

student at Institut Teknologi Sepuluh Nopember (ITS), working on computer vision for medical imaging.

lately most of my time goes into one question: what does a diffusion model actually *know* about a chest X-ray, and can we reuse that knowledge for classification or even 3D reconstruction, not just image generation.

### 🩻 what I've been building

<details>
<summary><b>VoluTB</b>: pseudo-CT from a single chest X-ray, for 3D TB cavity localization <i>(Gemastik XIX 2026)</i></summary>
<br>

- reconstructs a pseudo-CT volume from one chest X-ray with a diffusion model, then localizes TB cavities in 3D
- built with team Deenpeleb for Gemastik XIX 2026 (software development track)
- FastAPI service + React app: upload a CXR, get pseudo-CT, segmentation and a 3D view, ~16 s per case
- decision-support only, not a diagnostic tool

→ [repo](https://github.com/ilena031/Gemastik2026)
</details>

<details>
<summary><b>ChestX-Ray</b>: 6-class chest X-ray classification with diffusion features <i>(KCV Lab selection)</i></summary>
<br>

- uses a frozen Stable Diffusion U-Net as the feature extractor
- adds dual feature aggregation on top of it, then an MLP head
- classes: atelectasis, effusion, infiltration, nodule, pneumothorax, no finding

→ [repo](https://github.com/ilena031/ChestX-Ray)
</details>

### 🧪 what I work with

Python · PyTorch · diffusers · OpenCV · FastAPI · Next.js / React

### 📚 what I'm reading about

- diffusion models as representation learners
- domain gap in medical imaging (CXR ↔ CT)
- 3D reconstruction from 2D

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/ilena031/ilena031/output/snake.svg" width="100%" alt="snake eating my contribution graph" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/syahri-banun-b358b3262"><img src="https://img.shields.io/badge/LinkedIn-b9a0ea?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.kaggle.com/syahribanun"><img src="https://img.shields.io/badge/Kaggle-7ccfb4?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://instagram.com/syahribanunn"><img src="https://img.shields.io/badge/Instagram-f49ac1?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <a href="mailto:syahribanun03@gmail.com"><img src="https://img.shields.io/badge/Email-f2b38f?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>
