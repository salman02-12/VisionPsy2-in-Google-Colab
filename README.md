# 👁️ VisionPsy2 (VQA, OCR, Receipt JSON & Multi-Image Chat) in Google Colab

This repository provides a fast, easy-to-use Google Colab notebook for running **QVAC VisionPsy2** (`qvac/VisionPsy2-490M` and `qvac/VisionPsy2-850M`). Built on a compact vision-language architecture powered by Hugging Face `transformers`, it lets you extract structured JSON from receipts, run full-text OCR, analyze charts, hold multi-turn conversations about an image, and compare multiple images side-by-side—running smoothly on a free Google Colab T4 GPU (or even CPU).

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=SGlQsYfWMZM)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1ARLtsj1Ba3_BHwReH0yPcXzYL5s0NenF?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/VisionPsy2-in-Google-Colab/blob/main/VisionPsy2_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/9NFFC5STZSWUW)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages the complete VisionPsy2 image-to-text workflow into 5 simple cells:

1. **⚙️ Install Dependencies**: Automatically installs `transformers>=5.9`, `accelerate`, `torchvision`, `pillow`, and `matplotlib`, and reports your active PyTorch, TorchVision, and Transformers versions.
2. **🧠 Dual Model Selection & Auto Precision**:
   * **VisionPsy2-490M (~975 MB):** Ultra-fast model with a pruned Latin-script vocabulary.
   * **VisionPsy2-850M:** Best quality with full multilingual vocabulary supporting non-Latin scripts (Devanagari, Bengali, Arabic, CJK, and more).
   * **Smart Precision (`auto`):** Automatically selects `float16` on Colab T4, `bfloat16` on Ampere+ GPUs (L4/A100), and `float32` on CPU, with automatic VRAM cleanup when switching models.
3. **🖼️ Single-Image Analysis with Quick Presets (Cell 3)**:
   * Upload any `.jpg`, `.jpeg`, `.png`, or `.webp` image and run either a `Custom Prompt` or 4 built-in presets: **Extract Receipt JSON**, **Full Text OCR**, **Analyze Chart / Graph**, and **Detailed Description**.
   * Automatically handles VisionPsy2 formatting (image-before-text and `enable_thinking=False`), previews your uploaded photo, reports generation speed (`tok/s`), and saves context for follow-up chat.
   * Includes adjustable `MAX_NEW_TOKENS` (`32–1024`), `DO_SAMPLE`, and `TEMPERATURE` controls.
4. **💬 Multi-Turn Follow-Up Chat (Cell 4)**:
   * Ask unlimited follow-up questions about the image uploaded in Cell 3 without re-uploading it.
   * Tracks conversation turns automatically and includes a one-click `RESET_CHAT` toggle to start fresh.
5. **🖼️🖼️ Multi-Image Reasoning (Cell 5)**:
   * Upload 2 or more images at once (such as before/after photos, two receipts, or multiple charts) to compare and reason across them.
   * Displays all uploaded images side-by-side, generates wrapped responses with token-speed metrics, and cleans up temporary files automatically.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and select **T4 GPU** (CPU is also supported if needed).
3. Run **Cell 1 (Install Dependencies)** to install `transformers>=5.9` and the required vision packages.
4. Go to **Cell 2 (Download & Load VisionPsy2 Model)**:
   * Choose `qvac/VisionPsy2-490M` for maximum speed on English/Latin-script text, or `qvac/VisionPsy2-850M` for best quality and non-Latin scripts (Hindi, Bengali, Arabic, Chinese, etc.).
   * Leave `PRECISION` on `auto` and click **Play**.
5. **To Analyze a Single Image (Cell 3):**
   * Select a `PRESET` (`Extract Receipt JSON`, `Full Text OCR`, `Analyze Chart / Graph`, `Detailed Description`) or keep `Custom Prompt` and type your question in `CUSTOM_PROMPT`.
   * Click **Play** and upload your image when prompted.
6. **To Ask Follow-Up Questions (Cell 4):**
   * Type your next question in `FOLLOW_UP_QUESTION` and click **Play**—you can re-run Cell 4 as many times as you like without re-uploading the image.
   * Check `RESET_CHAT` and run Cell 4 whenever you want to clear the conversation history.
7. **To Compare Multiple Images (Cell 5):**
   * Type your comparison instruction in `MULTI_IMAGE_PROMPT`, click **Play**, and select 2 or more images at once to compare them side-by-side!

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Base Models:** [qvac / VisionPsy2-490M](https://huggingface.co/qvac/VisionPsy2-490M) & [qvac / VisionPsy2-850M](https://huggingface.co/qvac/VisionPsy2-850M)
