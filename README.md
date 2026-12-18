# Car License Plate Recognition Project
## Computer Vision Course 2026/2027

A two-stage Automatic License Plate Recognition (ALPR) system developed for the **POVa (2026/2027)** course. Given a vehicle image, the pipeline locates the license plate and reads its 7-character alphanumeric text string using the **[RodoSol-ALPR](https://github.com/raysonlaroca/rodosol-alpr-dataset)** dataset.

## Project Goal

1. **Stage 1 — License Plate Detection:** Fine-tune a CNN object detector (e.g., YOLOv8, SSD, or RetinaNet) to locate license plates and predict tight bounding boxes inside full toll-booth images.
2. **Stage 2 — Text Recognition (OCR):** Crop the detected plate and compare two neural network recognizers:
   * A lightweight **CNN+CTC** baseline (LPRNet/CRNN-style).
   * A fine-tuned **TrOCR** Transformer model.
3. **Layout Handling & Analysis:** Handle both single-row car plates and two-row motorcycle plates (via horizontal row-splitting and concatenation), and evaluate the pipeline across Brazilian and Mercosur plate formats as well as challenging visual conditions such as nighttime lighting, glare, tilt, and rain.

## Team

* **Maria Vieira (288931)** — Detection
* **Cláudia Faria (288936)** — CNN+CTC Baseline & Preprocessing
* **Vasco Costa (295025)** — TrOCR Recognizer & Error Analysis

## Results
All the outputs of the notebooks can be seen the team's [Google Drive folder](https://drive.google.com/drive/folders/1NwgjSc9VFBS3nRCFwjYvHpxHCF_gl_z-?usp=sharing)