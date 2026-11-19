# Lab Task 04 - Geometric Transformations with Custom Inputs

Digital Image Processing Lab, Department of Software Engineering, University of Azad Jammu and Kashmir
Lab Instructor: Engr. Fahad Nisar | Semester: Fifth | Session: 2024-28 (SE)

**Name:** Zarnab Fatima
**Roll No:** 2024-SE-14

## Contents
| Path | Description |
|---|---|
| `2024-SE-14-LAB04.ipynb` | Completed notebook (code, outputs, validation examples, checks, observations) |
| `input_image.png` | Input image (sample photo "chelsea" from scikit-image, CC0 public domain) |
| `outputs/` | Saved transformed images produced by the notebook |
| `requirements.txt` | Python packages needed |

## What the notebook does
- One reusable entry point: `transform(image, operation, **params)` for `scale`, `crop`, `flip`, `translate`, `rotate`.
- Operation and parameters are chosen by the user (interactive controls or `run_from_text` / `prompt_and_run`); nothing is hard-coded inside `transform`.
- Validation inside `transform` and on the typed text: non-numeric, NaN/infinity, scale <= 0, invalid crop box, unsupported interpolation/direction, empty or oversized output (max 8000 px per side, 25 million pixels).
- Demonstrations with custom values, interpolation comparison (nearest, bilinear, bicubic, Lanczos), rejected-input table, identity/correctness table, and short explanations.

## Run
```
conda install numpy opencv matplotlib pandas ipywidgets notebook      # or: pip install -r requirements.txt
jupyter notebook
```
Open the notebook and use `Kernel -> Restart & Run All`.
