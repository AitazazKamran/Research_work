Enhanced Deep Learning Framework for Phishing Detection

This repository contains the research and implementation details of an enhanced Deep Learning (DL) framework designed to detect phishing URLs. Building upon the DEPHIDES (Deep Learning Based Phishing Detection System) project, this research introduces architectural improvements such as Global Average Pooling (GAP), Batch Normalization, and extended input sequences to achieve superior adversarial robustness and detection accuracy.

📖 Table of Contents

Project Overview

Key Improvements

Architecture Comparison

Methodology

Results & Performance

Use Case: Corporate Email Security

Ablation Study

Conclusion

🔍 Project Overview

Phishing remains a dominant cybersecurity threat. While traditional ML and basic DL models (like the base DEPHIDES CNN) perform well, they often struggle with highly obfuscated URLs and adversarial manipulations. This project proposes an Enhanced 1D-CNN architecture that improves upon the base paper's performance by refining feature representation and regularization strategies.

🚀 Key Improvements

Compared to the base research, the proposed framework introduces:

Extended Input Window: Captures full paths and query strings instead of truncated sequences.

Higher Embedding Dimensions: Improved semantic representation of character-level relationships.

Global Average Pooling (GAP): Replaces the standard Flatten() layer to reduce parameter count and prevent overfitting.

Batch Normalization: Stabilizes internal covariate shift for faster and more stable convergence.

Weighted Loss Function: Specifically addresses class imbalance in phishing datasets.

🏗 Architecture Comparison

Aspect

Base Paper Model

Proposed Methodology

Input Features

Character-level URL only

Character-level + Lexical features

Architecture

Shallow CNN + Flatten

Multi-block CNN + BatchNorm + GAP

Sequence Length

Limited / Short

Increased (Full Path/Query)

Overfitting Control

Minimal

Heavy Regularization (Dropout + GAP)

Parameter Count

~223,000

~520,000

🛠 Methodology

The system follows a three-phase pipeline:

Preprocessing: URLs are tokenized at the character level and converted into dense vector embeddings.

Neural Architecture:

Stacked Conv1D Layers: Extracts local structural patterns.

Batch Normalization: Applied after convolution to stabilize training.

GAP Layer: Produces translation-invariant feature maps.

Optimization: Trained using Weighted Binary Cross-Entropy with Early Stopping and learning rate reduction on plateaus.

📊 Results & Performance

The proposed model demonstrates a clear improvement in stability and generalization.

Base Model Accuracy: 97.46%

Proposed Model Accuracy: 98.30% (Validation Peak)

Observations: The proposed model shows more stable convergence early in the training cycle and maintains high recall, effectively reducing False Negatives (missed phishing attempts).

🛡 Use Case: Corporate Email Security

The framework is designed for integration into Corporate Email Security Gateways.

Ingestion: Intercepts incoming emails.

Extraction: Parsers extract URLs from the body and headers.

Inference: The model predicts the probability of a phishing attempt.

Action: High-probability threats are automatically quarantined, while suspicious links trigger employee warnings.

🧪 Ablation Study

The study isolated specific enhancements to verify their impact:

GAP vs. Flatten: GAP was critical in preventing the model from simply memorizing training data.

BatchNorm & Dropout: Essential for reaching the 98.3% peak accuracy by reducing internal oscillation.

Sequence Length: Extending the window was the primary factor in detecting "deep" obfuscations in query parameters.

🏁 Conclusion

By modernizing the neural architecture with Global Average Pooling and Batch Normalization, this research provides a robust solution for real-time phishing detection. The system balances high-dimensional feature extraction with computational efficiency, making it ideal for enterprise-level security deployments.

This project is an evolution of the DEPHIDES research framework.
