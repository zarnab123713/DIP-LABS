# Lab Task 05 - Spatial Filtering and Convolution

Digital Image Processing Lab, Department of Software Engineering, University of Azad Jammu and Kashmir
Lab Instructor: Engr. Fahad Nisar | Semester: Fifth | Session: 2024-28 (SE)

**Name:** Zarnab Fatima
**Roll No:** 2024-SE-14

## Contents
| Path | Description |
|---|---|
| `2024-SET-YOUR_ROLL_NO-LAB05.ipynb` | Completed notebook: own `conv2d_loop`, verification against OpenCV, noise functions (seed=5), mean / Gaussian / median filters at 3x3, 5x5, 7x7, rule checks, both dry runs, grids, observations and viva answers |
| `figures/` | Saved copies of the noise grid, the filter grids, the kernel-size grid and the detail/edge figures |
| `Lab05_Report.docx` | Written report |
| `requirements.txt` | Python packages needed |

Test images come from `skimage.data` (`camera`, `coins`, `chelsea` converted to grayscale).

## Run
```
conda install numpy opencv matplotlib pandas scikit-image notebook      # or: pip install -r requirements.txt
jupyter notebook
```
Open the notebook and use `Kernel -> Restart & Run All` (about half a minute).
