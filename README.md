# Image Filtering and Restoration Lab

This repository contains practical exercises on **image filtering and restoration**, developed as part of the course *IMA201 – Image Processing*.  
It covers geometric transformations, linear and median filtering, inverse filtering, Wiener restoration, and theoretical comparisons.

---

## 📖 Project Overview

The lab introduces fundamental concepts of **filtering and restoration in digital images**.  
It explores how different filters respond to noise, how restoration methods recover blurred images, and how theoretical parameters influence practical results.

---

## 🛠️ Topics Covered

1. **Geometric Transformations**
   - Image rotation with nearest-neighbor vs. bilinear interpolation.
   - Effects of repeated rotations and downscaling artifacts.

2. **Filtering**
   - Linear filtering (convolution with Gaussian and constant kernels).
   - Median filtering for impulse noise reduction.
   - Comparison between linear and median filtering on noisy images.

3. **Image Restoration**
   - Inverse filtering: limitations in the presence of noise.
   - Identifying the convolution kernel from degraded images.
   - Wiener filtering: implementation, parameter tuning, and analysis of results.

4. **Applications**
   - Linear vs. median filtering noise reduction equivalence.
   - Theoretical calculation of Wiener filter parameters using spectral analysis.

---

---

## ⚙️ Requirements

- **Python 3.x**
- **NumPy**
- **Matplotlib**
- **SciPy**
- (Optional) **Spyder IDE** with Anaconda

Install dependencies with:

```bash
pip install numpy matplotlib scipy
```

🚀 How to Run

1. Download or clone the repository.

2. Place the provided images in the images/ folder.

3. Launch the starter Python script:

```bash
python src/TPfilt_restau.py
```

4. Explore the exercises step by step (linear filtering, median filtering, inverse/Wiener restoration).

📊 Results

- Compared the efficiency of linear vs. median filters on Gaussian and impulse noise.

- Observed the instability of inverse filtering when noise is present.

- Implemented the Wiener filter, demonstrating how tuning the λ parameter impacts restoration quality.

- Showed theoretical vs. experimental equivalence in noise reduction.