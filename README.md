# NeurogenerativeViT
NeurodegenerativeViT for classification of Alzheimers and Parkinsons Diseases with T1-weighted brain MRI

🧠 NDViT: Neurodegenerative Disease Classification using Hybrid Vision Transformer

NDViT is a deep learning model designed to classify neurodegenerative diseases (e.g., Alzheimer’s and Parkinson’s) from brain MRI scans. The model combines EfficientNet-B7 for local feature extraction and a Vision Transformer (ViT) for capturing global context. Fused features are passed through a lightweight classifier to perform multi-stage disease classification across five categories.

Key Features:

🧩 Hybrid CNN–Transformer architecture (EfficientNet-B7 + ViT)

🩻 Preprocessing pipeline with histogram matching, Sobel edge detection, and Laplacian sharpening

🔄 Data augmentation for robustness and improved generalization

📊 Evaluation metrics: accuracy, precision, recall, and F1-score

💾 Easily extensible PyTorch code for training and validation

Use Case:
Designed for MRI-based screening and early detection of neurodegenerative diseases, supporting medical research and decision-making.
