
# AG News Text Classification Using Multi-Kernel 1D CNN

## Project Overview
This project implements and compares three deep learning models for text classification using the AG News dataset.

## Models Implemented
1. Mean-Pooled Embedding Baseline
2. Multi-Kernel 1D CNN
3. Gated Multi-Kernel 1D CNN

## Student-Designed Extension
A gated convolution mechanism is introduced into the multi-kernel CNN. The gating mechanism learns to control the contribution of convolutional features.

## Dataset
AG News dataset containing four news categories:
- World
- Sports
- Business
- Sci/Tech

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- Macro F1-score
- Confusion Matrix

## Ablation Study
The gated multi-kernel CNN is compared against the standard multi-kernel CNN to evaluate the contribution of the gating extension.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Hugging Face Datasets

## How to Run
1. Clone the repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open `AG_News_MultiKernel_CNN.ipynb` in Jupyter Notebook or VS Code.
4. Execute all cells sequentially.

## Repository Structure

```text
AG-News-MultiKernel-CNN/
├── AG_News_MultiKernel_CNN.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── artifacts/
    ├── test_results.csv
    └── label_names.json
```

## Author
AG News Multi-Kernel CNN Text Classification Project
