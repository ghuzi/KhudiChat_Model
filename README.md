# KhudiChat — MobileBERT Event Detection Model

Fine-tuned MobileBERT on SNIPS dataset for schedule-related intent
classification (meeting, alarm, reminder, deadline).

## Results
- **91% validation accuracy**
- Optimized for on-device deployment via TensorFlow Lite

## Dataset
- SNIPS Built-in Intents (Hugging Face)
- CLINC OOS Dataset (Hugging Face)
- 500 custom event sentences + 500 non-event sentences
- Total: ~5,000 labeled sentences

## Tech Stack
- Python, PyTorch, HuggingFace Transformers
- scikit-learn, Google Colab

## How to Run
1. Clone the repo
2. pip install -r requirements.txt
3. Open Mobile_Bert.ipynb in Jupyter or Colab
4. Run all cells

## Model
Fine-tuned model weights available on request.
