# Multi-Label Cardiac Abnormality Detection (BioMed Datathon — BME Fest 2.0)

**Team:** KeepHopeAlive | **Achievement:** Joint 2nd Runner-Up (mHealth Lab, BUET & Aurora Consulting)

Multi-label deep learning pipeline for classifying valvular cardiovascular diseases from multi-position heart sound recordings using the **BUET Multi-disease Heart Sound (BMD-HS)** dataset.

---

## Problem & Target Labels
Each patient sample consists of **8 stethoscope recordings** across 4 auscultation positions (`Aor`, `Mit`, `Pul`, `Tri`) in both sitting (`sit`) and supine (`sup`) postures. The model predicts five binary labels per patient:
* **AS:** Aortic Stenosis
* **AR:** Aortic Regurgitation
* **MR:** Mitral Regurgitation
* **MS:** Mitral Stenosis
* **N:** Normal

---

## Repository Structure
* `signal-mutli-label.ipynb` — End-to-end preprocessing, Mel-spectrogram generation, 5-fold Xception training, and submission generation.
* `KeepHopeAlive.pptx` — Stage round presentation slides.

## Requirements
```bash
pip install numpy pandas matplotlib seaborn librosa scipy scikit-learn tensorflow tqdm
