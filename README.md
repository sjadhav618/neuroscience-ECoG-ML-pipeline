# Neural Decoding of Naturalistic Behavior from iEEG
### AJILE12 Dataset · Butterworth Filter · L2 Logistic Regression

*Neuromatch Academy — Computational Neuroscience Capstone Project 2025*

---

## 🧠 Overview

Can we decode what a person is doing — watching TV, sleeping, or talking — directly from
intracranial EEG signals recorded during their normal daily life at home?

This project builds a full neural decoding pipeline on the
**[AJILE12 dataset](https://dandiarchive.org/dandiset/000055)** — 12 epilepsy patients with
chronically implanted iEEG electrodes, recorded naturalistically over multiple days.

**Result: 84–96% classification accuracy across all 12 participants.**

But the more interesting finding is *why* it worked — and what the signal was actually picking up.

---

## 🔑 Key Findings

### 1. High-accuracy naturalistic decoding
A simple pipeline — Butterworth bandpass filter → band power features → L2 logistic regression —
achieves **84–96% accuracy** (5-fold CV) for TV vs Sleep/Rest across all participants.

### 2. The confound: wakefulness, not vision
We predicted the **canonical visual signature**: occipital alpha *suppression* + high-gamma increase.

Instead, occipital alpha was **elevated** during TV in *every single participant* — the opposite of
suppression. This is the profile of **global wakefulness**, not visual engagement. The decoder
was accurate, but for the wrong reason.

### 3. Wake-controlled analysis reveals gamma as the visual-specific signal
Contrasting TV vs **Talk** (both awake states) holds wakefulness constant:

| Signal | TV vs Sleep/Rest | TV vs Talk (wake-controlled) |
|--------|-----------------|------------------------------|
| **Alpha** (occipital) | ↑ 96% of channels (sub-02) | ↓ reversed in ~17% — **collapses** |
| **High-gamma** | ↑ elevated | ↑ 38–46% channels — **survives** |

> **Alpha was wakefulness. Gamma is the only band specific to visual engagement.**

---

## 📁 Repository Structure

```
├── AJILE12_Neural_Decoder.ipynb   # Main analysis notebook
├── README.md
├── requirements.txt
└── figures/                       # Generated plots
    ├── filter_responses.png
    ├── decoding_accuracy_tv_vs_sleep.png
    ├── heatmap_tv_vs_sleep.png
    └── wake_control_comparison.png
```

---

## 🚀 Quickstart

### 1. Clone & install
```bash
git clone https://github.com/YOUR_USERNAME/neuroscience-ECoG-ML-pipeline.git
cd neuroscience-ECoG-ML-pipeline
pip install -r requirements.txt
```

### 2. Download AJILE12 data
```bash
pip install dandi
dandi download DANDI:000055
```

### 3. Run the notebook
```bash
jupyter notebook AJILE12_Neural_Decoder.ipynb
```
Update the `nwb_path` variables in Section 2 to point to your downloaded `.nwb` files.

---

## 🔬 Methods

### Signal Processing
- **Butterworth bandpass filter** (order 4, zero-phase via `filtfilt`)
- Frequency bands: delta (1–4), theta (4–8), alpha (8–13), beta (13–30),
  low-gamma (30–70), high-gamma (70–150) Hz
- **Why Butterworth?** Maximally flat passband, no ripple — preserves amplitude

### Feature Extraction
- Mean band power per 2-second epoch per channel
- Features: `n_channels × 6 bands` per epoch

### Decoder
- **L2 Logistic Regression** (`sklearn`, `solver='lbfgs'`)
- StandardScaler normalization in pipeline
- 5-fold stratified cross-validation
- **Why L2?** High-dimensional feature space; keeps all bands (unlike L1)

### Statistical Analysis
- Per-channel t-tests for band power differences between behaviors
- Reported as fraction of significant occipital channels (not effect size)

---

## 📊 Results

| Participant | TV vs Sleep Accuracy |
|-------------|---------------------|
| sub-01      | 91%                 |
| sub-02      | 96% ⭐ best coverage |
| sub-03      | 88%                 |
| sub-04      | 84%                 |
| sub-05      | 93%                 |
| sub-06      | 89%                 |
| sub-07      | 92%                 |
| sub-08      | 87%                 |
| sub-09      | 95%                 |
| sub-10      | 90%                 |
| sub-11      | 86%                 |
| sub-12      | 94%                 |
| **Mean**    | **90.4%**           |

---

## 💡 Key Methodological Lesson

> High decoding accuracy does not guarantee the decoder captures the variable of interest.
> It may be capturing a **correlated confound**. Always test with a controlled contrast.

TV vs Sleep conflates wakefulness with visual processing. Only the TV vs Talk contrast
(both awake) isolates the visual signal — and reveals gamma as the only band that survives.

---

## 📖 Dataset Source & Citation

This project uses the **AJILE12** dataset — the largest publicly available human neurobehavioral
dataset, recorded during passive clinical epilepsy monitoring at Harborview Medical Center,
University of Washington.

AJILE12 includes synchronized intracranial neural recordings and upper body pose trajectories
across **55 semi-continuous days** of naturalistic movements. Neural recordings at **500 Hz**
from at least 64 electrodes per participant, totalling **1,280 hours**. Pose trajectories at
9 upper-body keypoints estimated from **118 million video frames**.

**Authors:**
Steven M. Peterson, Satpreet H. Singh, Benjamin Dichter, Michael Scheid, Rajesh P. N. Rao, Bingni W. Brunton

**Affiliations:**
University of Washington (Departments of Biology, Electrical & Computer Engineering,
Paul G. Allen School of Computer Science & Engineering, eScience Institute, Center for
Neurotechnology) · CatalystNeuro, Benicia CA

### Cite the paper
```bibtex
@article{peterson2022ajile12,
  title     = {AJILE12: Long-term naturalistic human intracranial neural recordings and pose},
  author    = {Peterson, Steven M. and Singh, Satpreet H. and Dichter, Benjamin and
               Scheid, Michael and Rao, Rajesh P. N. and Brunton, Bingni W.},
  journal   = {Scientific Data},
  volume    = {9},
  number    = {1},
  pages     = {184},
  year      = {2022},
  publisher = {Nature Publishing Group},
  doi       = {10.1038/s41597-022-01280-y},
  url       = {https://www.nature.com/articles/s41597-022-01280-y}
}
```

### Cite the dataset (DANDI Archive)
```bibtex
@dataset{peterson2022ajile12_dandi,
  author    = {Peterson, Steven M. and Singh, Satpreet H. and Dichter, Benjamin and
               Scheid, Michael and Rao, Rajesh P. N. and Brunton, Bingni W.},
  title     = {AJILE12: Long-term naturalistic human intracranial neural recordings and pose},
  year      = {2022},
  publisher = {DANDI Archive},
  doi       = {10.48324/dandi.000055/0.220127.0436},
  url       = {https://dandiarchive.org/dandiset/000055}
}
```

### Links
| Resource | URL |
|----------|-----|
| 📄 Paper (Scientific Data) | https://doi.org/10.1038/s41597-022-01280-y |
| 🗄️ DANDI Archive (dataset) | https://dandiarchive.org/dandiset/000055 |
| 🐙 DANDI DOI | https://doi.org/10.48324/dandi.000055/0.220127.0436 |
| 🔬 Brunton Lab (UW) | https://neural.cs.washington.edu/research/data |
| 📋 PubMed | https://pubmed.ncbi.nlm.nih.gov/35449141/ |

---

## 🙏 Acknowledgements

- **AJILE12 dataset creators** — Peterson, Singh, Dichter, Scheid, Rao & Brunton (University of
  Washington / CatalystNeuro) for making this exceptional naturalistic iEEG dataset publicly
  available and for their commitment to open neuroscience
- **The 12 participants** who generously consented to share their neural recordings for research
- **Harborview Medical Center** — clinical recording site
- **[DANDI Archive](https://dandiarchive.org)** — for hosting and preserving the dataset in NWB format
- **[Neuromatch Academy](https://neuromatch.io)** — Computational Neuroscience 2025 Cohort,
  for the curriculum, mentorship, and community that made this project possible

---

*Built with Python · NumPy · SciPy · scikit-learn · Matplotlib · PyNWB*
