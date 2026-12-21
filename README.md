# Car License Plate Recognition Project
## Computer Vision Course 2026/2027

A two-stage Automatic License Plate Recognition (ALPR) system developed for the **POVa (2026/2027)** course. 
The system detects license plates, corrects their perspective and recognizes their seven-character alphanumeric strings.

## Dataset
We use the **[RodoSol-ALPR](https://github.com/raysonlaroca/rodosol-alpr-dataset)**, with 20,000 images of cars and motorcycles with Brazilian and Mercosur plates. The official splits are preserved: 8,000 training, 4,000 validation and 8,000 test images.

## Project Goal

1. **Stage 1 — License Plate Detection:** Fine-tune YOLOv8n-Pose to detect license plates and predict their four corners. The original YOLOv8n bounding-box detector is retained as a baseline.
2. **Plate Preprocessing:** Correct perspective distortion using homography and handle double-row plates using adaptive Sobel-based row splitting.
3. **Stage 2 — Text Recognition (OCR):** Compare a hybrid CNN-CTC recognizer, using separate full-plate and rowwise models, with a fine-tuned TrOCR Transformer model.
4. **Layout Handling & Analysis:** Measure exact-match accuracy and Character Error Rate (CER) across Brazilian and Mercosur car and motorcycle plates.

## CNN-CTC results

| Evaluation | Validation accuracy | Validation CER | Test accuracy | Test CER |
| --- | ---: | ---: | ---: | ---: |
| Ground-truth rectified crops | 92.30% | 1.46% | 93.34% | 1.36% |
| End-to-end | 90.65% | 1.94% | **91.38%** | **1.85%** |

The end-to-end test result includes all 8,000 test images (7,310 exact matches and 7,988 usable crops).

### Preprocessing experiments

The following methods were evaluated on the validation set using the same hybrid CNN-CTC recognizer.

| Method | Plate accuracy |
| --- | ---: |
| Bounding-box crops | 54.95% |
| Classical OpenCV with CLAHE and layout routing | 65.40% |
| YOLOv8n-Pose + perspective rectification | **90.475%** |

The predicted-corner approach was selected based on validation results.

## How to Run

Run notebooks 01–06 in order using Google Colab. The dataset, trained checkpoints, preprocessing archives and evaluation results are stored in the team's Google Drive folder under `POVa_project/outputs/`.

The pipeline also requires `annotations_master.csv` and `labels_gt.csv`, generated during the initial detection and preprocessing experiments.

Training is disabled by default to reuse existing checkpoints. Enable test evaluation only after completing validation and selecting the final configuration.

The `baseline/` and `experiments/` directories contain the original detector and alternative preprocessing approaches.


## Team

* **Maria Vieira (288931)** — Detection
* **Cláudia Faria (288936)** — CNN+CTC Recognition & Plate Preprocessing
* **Vasco Costa (295025)** — TrOCR Recognizer & Error Analysis

## Results
All the outputs of the notebooks can be seen the team's [Google Drive folder](https://drive.google.com/drive/folders/1NwgjSc9VFBS3nRCFwjYvHpxHCF_gl_z-?usp=sharing)