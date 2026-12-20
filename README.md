<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/header-dark.png">
  <img src="assets/art/header-light.png" width="100%" alt="Contour lines traced from CrowdSense's predicted crowd density, summed over a short clip of people crossing a plaza.">
</picture>

I work on visual and multimodal machine learning, with a growing focus on AI safety, privacy, and reliability under distribution shift. I came to this through computer vision, after watching a model I had trained fail on people who were missing from its training data. Since then my research has looked at how models behave outside clean benchmark settings: multimodal learning and fusion, reliability under dataset shift, and what information survives anonymization.

I work as an ML engineer, and mentored student research at KAUST Academy in 2026.

[Website](https://safwanx.github.io) · [Google Scholar](https://scholar.google.com/citations?user=Bl3jULcAAAAJ&hl=en) · [CV](https://safwanx.github.io/assets/Safwan_CV.pdf?v=20261220) · [LinkedIn](https://www.linkedin.com/in/safwan-nabeel-a499581b9/) · [Email](mailto:safwanxnabeel@outlook.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/rule-1-dark.png">
  <img src="assets/art/rule-1-light.png" width="100%" alt="">
</picture>

### Research

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/figures/privacy-dark.png">
  <img align="right" width="230" src="assets/figures/privacy-light.png" alt="Rank-1 identification: face recognition falls from 83.1% to 3.4% after face blurring, while person re-identification only moves from 85.3% to 84.7%.">
</picture>

**Anonymized but Not Anonymous: Multi-Cue Identity Leakage in Privacy-Preserving Action Recognition**<br>
**Safwan Nabeel**, Farah AlShiha, Muzammil Behzad<br>
*ACCV 2026* · [Paper](https://openaccess.thecvf.com/content/ACCV2026/papers/Nabeel_Anonymized_but_Not_Anonymous_Multi-Cue_Identity_Leakage_in_Privacy-Preserving_Action_ACCV_2026_paper.pdf) · [Code](https://github.com/safwanx/anonymized-not-anonymous) · [Project](https://brain-lab-ai.github.io/Anonymized-But-Not-Anonymous/)<br>
Hiding a face is not the same as hiding a person. Blurring faces cut face recognition from 83.1% to 3.4%, while person re-identification barely moved, from 85.3% to 84.7%.

<br clear="right">

**TWASEL at SignEval 2026: Adaptive Multi-Stream Pose Fusion for Continuous Sign Language Recognition**<br>
Sadam Al-Azani, **Safwan Nabeel**, Qasim Al Mahfood, Mohanad Mohamed<br>
*CVPR Workshops 2026* · [Paper](https://openaccess.thecvf.com/content/CVPR2026W/MSLR/papers/Al-Azani_TWASEL_at_SignEval_2026_Adaptive_Multi-Stream_Pose_Fusion_for_Continuous_CVPRW_2026_paper.pdf) · [Code](https://github.com/sazani/TWASEL-SignLang)<br>
Sign language recognition from body, hand, and facial movement. The model learns which signals to use over time and reached 16.62% word error rate on the SignEval test set.

<a href="https://openaccess.thecvf.com/content/CVPR2026W/MSLR/papers/Al-Azani_TWASEL_at_SignEval_2026_Adaptive_Multi-Stream_Pose_Fusion_for_Continuous_CVPRW_2026_paper.pdf"><img src="assets/figures/twasel-architecture.png" width="100%" alt="Figure 1 of the TWASEL paper: pose input is preprocessed, split into body, left-hand, right-hand, and face streams with velocity features, encoded per region, combined by gated fusion, passed through a six-block Conformer, and decoded with a CTC head and an autoregressive gloss decoder."></a>

<br clear="right">

<img align="right" width="230" src="assets/figures/crowd-stadium.jpg" alt="JHU-CROWD++ image 0814: a snowy stadium with 8,994 annotated people.">

**Are Crowd Counts Reliable? Post-Hoc Reliability Assessment for Crowd Counting Under Dataset Shift**<br>
**Safwan Nabeel**, Sadam Al-Azani, Muhammad Shahid Jabbar<br>
*Under review at IJCV*<br>
Estimating a crowd counter's error risk without retraining it. Keeping the 80% of images ranked most reliable reduced mean absolute error by 19–68% across seven settings, though calibration did not hold up after dataset shift. In this stadium of 8,994 people, one counter predicted 134 and still rated itself low risk.

<br clear="right">

**Site-Level Leakage in Pathology Foundation-Model Features**<br>
*Under review*<br>
Ongoing work examining whether standard multi-center harmonization removes hospital-identifying signals from pathology foundation-model representations, and how to reduce that leakage without relying on site labels. Details and paper will be available once published.

<br clear="right">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/rule-2-dark.png">
  <img src="assets/art/rule-2-light.png" width="100%" alt="">
</picture>

### Projects

<a href="https://github.com/safwanx/CrowdSense"><img align="right" width="230" src="assets/figures/crowdsense.gif" alt="CrowdSense on overhead footage: each person ringed by contour lines of the predicted density."></a>

**[CrowdSense](https://github.com/safwanx/CrowdSense)**: crowd counting and density estimation behind a FastAPI app. The rings are its predicted density on real footage, and the lines at the top of this page are the same predictions summed over a few seconds.

**Video-to-text summarization**: YOLO selects frames, Florence-2 describes them, and Command R+ turns them into rolling one-minute summaries of live or recorded video.

<br clear="right">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/rule-3-dark.png">
  <img src="assets/art/rule-3-light.png" width="100%" alt="">
</picture>

### Recognition

- 2nd place, GSR Hackathon, KFUPM, 2025
- Best Poster, Undergraduate AI Projects Showcase, KFUPM, 2024
- 1st place, Cybersecurity category, Future Technologies, MCIT, 2024
- Global Top 10 and People's Choice, Kaspersky Secure IT Cup, 2023
- Ranked 2nd of 65 in Computer Information Systems, IAU

<sub>Python, PyTorch, OpenCV, scikit-learn, FastAPI, Linux, LaTeX. Off the clock: F1, frisbee, photography, hiking, board games.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/footer-dark.png">
  <img src="assets/art/footer-light.png" width="100%" alt="">
</picture>
