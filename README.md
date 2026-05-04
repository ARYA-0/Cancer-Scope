# CancerScope 🔬

> AI-powered histopathology image classifier for prostate and ovarian cancer detection, built on a fine-tuned ConvNeXtV2-Tiny backbone.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-ee4c2c?style=flat-square&logo=pytorch)
![timm](https://img.shields.io/badge/timm-ConvNeXtV2--Tiny-orange?style=flat-square)
![Flask](https://img.shields.io/badge/Backend-Flask-black?style=flat-square&logo=flask)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Overview

CancerScope is a research-grade web application that uses a fine-tuned **ConvNeXtV2-Tiny** model to classify histopathology slide images as cancerous or non-cancerous. It supports two cancer types:

| Cancer Type | Task | Accuracy |
|---|---|---|
| Prostate | Binary (Cancerous / Non-cancerous) | **95%** |
| Ovarian | 5-class subtype detection | **86%** |

The backend runs in **Google Colab** (leveraging free GPU), exposed via **ngrok**, and the frontend is a standalone HTML file that can be opened locally in any browser.

---

## Features

- 🧬 **Dual model support** — switch between prostate and ovarian cancer classifiers
- 🖼️ **Drag-and-drop image upload** — supports PNG, JPG, TIFF, BMP
- 📊 **Confidence scoring** — displays prediction probability with animated bar
- 🏷️ **Subtype classification** — ovarian model identifies Clear Cell, Endometrioid, Mucinous, and Serous subtypes
- 📋 **Scan history** — tracks results across multiple images in a session
- 📈 **Session statistics** — live counters for total scans, positives, and negatives
- 🌐 **No CORS issues** — designed to run locally, bypassing browser security restrictions

---

## Model Details

Both models use the **ConvNeXtV2-Tiny** architecture from the `timm` library, fine-tuned from scratch on domain-specific histopathology datasets.

### Prostate Model
- **Classes:** `Non-cancerous`, `Cancerous`
- **Input size:** 224 × 224
- **Normalization:** ImageNet mean/std

### Ovarian Model
- **Classes:** `Clear_Cell`, `Endometrioid`, `Mucinous`, `Non_Cancerous`, `Serous`
- **Input size:** 224 × 224
- **Normalization:** ImageNet mean/std

---

## Project Structure

```
cancerscope/
│
├── cancer_detector.html        # Standalone frontend UI (open locally)
├── CancerScope_Colab.ipynb     # Google Colab notebook (training + server)
└── README.md
```

---

## Getting Started

### Prerequisites

- Google account (for Colab + Drive)
- Fine-tuned model `.pth` files saved to Google Drive
- A modern browser (Chrome recommended)

### 1. Open the Colab Notebook

Upload `CancerScope_Colab.ipynb` to Google Colab and mount your Google Drive.

### 2. Install Dependencies

```python
!pip install flask flask-cors pyngrok pillow timm -q
```

### 3. Run the Backend Server

Paste your model paths and run the server cell. The Flask app starts in a background thread:

```python
import threading
from pyngrok import ngrok

# Starts Flask in background so ngrok can run
thread = threading.Thread(target=lambda: app.run(port=5000, use_reloader=False))
thread.daemon = True
thread.start()

# Expose via ngrok
ngrok.set_auth_token("YOUR_NGROK_TOKEN")
public_url = ngrok.connect(5000)
print("Endpoint:", public_url)
```

> Get a free ngrok token at [ngrok.com](https://ngrok.com)

### 4. Open the Frontend

1. Download `cancer_detector.html`
2. Open it directly in your browser (double-click or `File → Open`)
3. Paste the ngrok URL into the **Backend Connection** field
4. Click **Test** to verify the connection
5. Upload a histopathology slide image and click **Analyze Slide**

---

## API Reference

The Flask backend exposes two endpoints:

### `GET /health`
Returns server status.
```json
{ "status": "ok" }
```

### `POST /predict`
Accepts a multipart form with an image file and cancer type.

**Request**
| Field | Type | Description |
|---|---|---|
| `image` | File | Histopathology slide image |
| `cancer_type` | String | `"prostate"` or `"ovarian"` |

**Response**
```json
{
  "prediction": "cancerous",
  "confidence": 0.9341,
  "label": 1,
  "label_name": "Cancerous"
}
```

For ovarian cancer, `label_name` will be one of: `Clear_Cell`, `Endometrioid`, `Mucinous`, `Non_Cancerous`, `Serous`.

---

## Why Local HTML?

The frontend is a plain `.html` file rather than a hosted web app intentionally. Hosted pages (including tools like Claude.ai) enforce browser **CORS policies** that block cross-origin requests to ngrok URLs. Opening the file locally bypasses this restriction entirely — no server setup needed on the frontend side.

---

## Disclaimer

> ⚠️ **CancerScope is a research tool only.** It is not intended for clinical use and should not be used as a substitute for professional medical diagnosis. Always consult a qualified pathologist for medical decisions.

---

## Tech Stack

| Component | Technology |
|---|---|
| Model architecture | ConvNeXtV2-Tiny (`timm`) |
| Training framework | PyTorch |
| Backend server | Flask + flask-cors |
| Tunnel | ngrok / pyngrok |
| Frontend | Vanilla HTML/CSS/JS |
| Runtime | Google Colab |

---

## Acknowledgements

- [timm](https://github.com/huggingface/pytorch-image-models) by Hugging Face — model zoo used for ConvNeXtV2
- [ConvNeXt V2](https://arxiv.org/abs/2301.00808) — Woo et al., 2023
- Histopathology datasets used for fine-tuning

---

*Built as part of a major project in AI-assisted medical imaging.*
