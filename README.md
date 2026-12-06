# Automatic License Plate Recognition (ALPR)

Two-stage Automatic License Plate Recognition (ALPR) system developed for the **POVa (2026/2027)** course. Given a full vehicle image, the pipeline locates the license plate and transcribes its 7-character alphanumeric string, comparing a lightweight **CNN+CTC** baseline against a fine-tuned **TrOCR** Transformer on the **RodoSol-ALPR** dataset.

## Team

* **Maria Vieira (288931)** — *Detection:* Annotation parsing (4-corner coordinates to bounding boxes), CNN detector fine-tuning, NMS/threshold tuning, detection metrics.
* **Cláudia Faria (288936)** — *CNN+CTC Baseline:* Plate cropping & two-row motorcycle preprocessing, CNN+CTC recognizer training, augmentation, plate- and character-level metrics.
* **Vasco Costa (295025)** — *Transformer Recognizer:* TrOCR fine-tuning, baseline comparison, subset and environmental error analysis.

---

## System Architecture

1. **Stage 1 — License Plate Detection:** Fine-tuned CNN object detector (Ultralytics YOLO / torchvision SSD or RetinaNet) that predicts axis-aligned bounding boxes for license plates.
2. **Preprocessing & Layout Handling:** Crops the detected plate region. Single-row car plates are passed directly to Stage 2, while two-row motorcycle plates undergo horizontal row-splitting and concatenation into a unified single-row sequence.
3. **Stage 2 — Optical Character Recognition (OCR):**
   * **Baseline:** Lightweight CNN+CTC model (LPRNet/CRNN-style) trained over a 36-character Latin alphanumeric vocabulary (`A–Z`, `0–9`).
   * **Transformer:** Fine-tuned pre-trained **TrOCR** model adapted to 7-character plate strings.

---

## Dataset

This project uses the **[RodoSol-ALPR](https://github.com/raysonlaroca/rodosol-alpr-dataset/)** dataset (Laroca et al., VISAPP 2022), consisting of **20,000** real-world toll-booth images ($1280 \times 720$ px) annotated with plate strings and four exact corner coordinates:

* **4 Balanced Subsets (5,000 images each):**
  * Cars — Brazilian plates (single-row)
  * Cars — Mercosur plates (single-row)
  * Motorcycles — Brazilian plates (two-row)
  * Motorcycles — Mercosur plates (two-row)
* **Official Stratified Split:** 40% Train (8,000) / 20% Validation (4,000) / 40% Test (8,000).

---
