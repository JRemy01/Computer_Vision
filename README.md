# Computer Vision Project - CIFAR-10 Image Analysis

A Computer Vision project that demonstrates image histogram analysis using Python, OpenCV, and NumPy.

## Project Overview

This project performs image analysis on CIFAR-10 dataset images, focusing on:
- **Grayscale Histogram Computation**: Calculate and visualize histograms of grayscale images
- **RGB Channel Analysis**: Extract and analyze individual color channel distributions
- **Image Visualization**: Display original images alongside their histogram representations

## Features

- Image reading and preprocessing using OpenCV
- Grayscale image conversion and histogram calculation
- RGB channel separation and individual histogram generation
- Visualization using Matplotlib with support for log-scale display
- CIFAR-10 dataset integration

## Dataset

The project includes the **CIFAR-10 dataset** in the `data/cifar-10-batches-py/` directory:
- 5 training batches (`data_batch_1` through `data_batch_5`)
- 1 test batch (`test_batch`)
- Dataset metadata (`batches.meta`)

## Requirements

- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## Installation

1. Clone or download this repository
2. Install required packages:
```bash
pip install opencv-python numpy matplotlib
```

## Usage

Open and run the Jupyter notebook:
```bash
jupyter notebook coding_excercise.ipynb
```

The notebook contains the following workflow:
1. Import necessary libraries (OpenCV, NumPy, Matplotlib)
2. Read and convert images to grayscale
3. Calculate and visualize grayscale histograms
4. Extract RGB channels separately
5. Generate individual color channel histograms
6. Display comparative visualizations

## File Structure

```
Computer_Vision/
├── README.md                    # This file
├── coding_excercise.ipynb       # Main Jupyter notebook
└── data/
    └── cifar-10-batches-py/     # CIFAR-10 dataset
        ├── batches.meta
        ├── data_batch_1-5
        ├── test_batch
        └── readme.html
```

## Key Functions Used

- `cv2.imread()`: Read image files
- `cv2.cvtColor()`: Convert color spaces (BGR to Grayscale)
- `cv2.calcHist()`: Calculate image histograms
- `np.histogram()`: Compute histograms for array data
- `plt.imshow()`: Display images
- `plt.plot()`: Plot histogram data

## Notes

- Images are read in BGR format by OpenCV; convert to RGB for proper color display
- Histogram visualization supports both linear and logarithmic scales
- The project demonstrates both OpenCV and NumPy approaches to histogram calculation

## Author

Created as a computer vision coding exercise

---

For questions or improvements, feel free to contribute!
