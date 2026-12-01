# 🍕🐶 Food or Friend?

A **ResNet-18** binary image classifier (**Animal vs. Food**) trained on a curated dataset with **Grad-CAM** visual explanations and an adversarial **lookalike stress-test** (e.g., croissants vs. curled sleeping cats, fried chicken vs. poodles, blueberry muffins vs. chihuahuas).

## Live Interactive Demo

👉 **Shareable Web Demo (GitHub Pages):** https://julievanrooijen.github.io/ml_project_julie/

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/julievanrooijen/ml_project_julie/blob/main/FoodOrFriend.ipynb)

### What Visitors Can Do in the Web Demo
1. **Live Classifier + Grad-CAM (100% In-Browser):** Upload or drop any photo (or click a quick sample). `ResNet-18` runs directly in the browser via **ONNX Runtime Web** (`docs/assets/food_or_friend.onnx`) — no backend server required — and overlays a live **Grad-CAM** attention heatmap.
2. **Lookalike Quiz:** Test whether you can tell tricky food/animal lookalikes apart, then compare your guess against the true label, ResNet-18's prediction, and its Grad-CAM heatmap.
3. **Grad-CAM Explorer:** Browse validation and lookalike samples, filter by AI mistakes, and inspect attention maps.
4. **Benchmark & Method:** Review the evaluation metrics and data pipeline.

## Benchmark Results

| Evaluation Split | Accuracy | Correct / Total |
| --- | --- | --- |
| Standard Validation | **98.3%** | 59 / 60 |
| Lookalike Stress-Test | **77.9%** | 74 / 95 |

Visual lookalikes cause a **20.4 percentage-point accuracy drop** compared to standard validation images, highlighting how texture and shape similarity (curled fur, golden crust, spotted patterns) can trigger high-confidence misclassifications.

## Project Structure

```text
.
├── FoodOrFriend.ipynb          # Portable Colab + local notebook (data, training, ONNX export, Gradio)
├── docs/
│   ├── index.html              # Interactive GitHub Pages demo (ONNX Runtime Web + Quiz + Explorer)
│   └── assets/
│       ├── food_or_friend.onnx # Self-contained ResNet-18 + CAM ONNX model (42.6 MB)
│       └── showcase_data.json  # Evaluation metrics & pre-computed Quiz/Explorer samples
├── requirements.txt            # Python dependencies
└── README.md
```

## Run Locally

1. **Preview the web demo locally:**
   ```bash
   python -m http.server -d docs 8000
   ```
   Then open `http://localhost:8000` in your browser.

2. **Re-run the notebook / retrain the model:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   jupyter lab FoodOrFriend.ipynb
   ```
   To launch the optional local Gradio UI inside `FoodOrFriend.ipynb`, set `RUN_GRADIO = True` in Cell 1.

## GitHub Pages Setup

In your GitHub repository settings:
1. Go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/docs`**, then click **Save**.
4. Your demo will be live at `https://julievanrooijen.github.io/ml_project_julie/`.
