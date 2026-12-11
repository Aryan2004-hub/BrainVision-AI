# BrainVision-AI
🧠 NeuroVision AI   ( Dataset is private )

Explainable Multiclass Brain Tumor Classification Using Deep Learning

NeuroVision AI is an AI-powered medical imaging research project designed to classify brain MRI scans into 10 different categories using a deep learning-based computer vision architecture.

The system uses EfficientNetB0 with transfer learning to extract meaningful features from MRI images and perform multiclass classification. Beyond conventional image classification, NeuroVision AI incorporates Explainable AI (XAI), confidence-based prediction validation, and a lightweight language model interpreter to make model outputs more understandable and interpretable.

The project focuses on addressing limitations in conventional brain tumor classification approaches, including limited classification categories, class imbalance, potential duplicate-image data leakage, and a lack of visual explanations for model predictions.

🎯 Project Objectives

- Develop a deep learning model capable of classifying 10 brain MRI categories.
- Implement a balanced dataset to reduce class-related training bias.
- Apply transfer learning using EfficientNetB0.
- Integrate Grad-CAM to visualize regions influencing model predictions.
- Introduce confidence-based triage to identify uncertain predictions.
- Generate structured explanations using a QLoRA-based language model interpreter.
- Develop an interactive interface for MRI classification and result visualization.

🚀 Key Features

1. Multiclass Brain Tumor Classification

Uses EfficientNetB0 to classify MRI images into 10 categories, including nine tumor categories and one no-tumor category.

2. Transfer Learning

Implements a two-stage training strategy:

- Stage 1: Train the classification head for up to 30 epochs.
- Stage 2: Fine-tune the top 30 convolutional layers for up to 14 epochs using a lower learning rate.

Batch normalization layers are frozen during fine-tuning.

3. Balanced Dataset

Uses 6,000 MRI samples distributed equally across 10 categories:

- 500 training images per class.
- 100 testing images per class.

4. Data Leakage Verification

Uses SHA-256 cryptographic hashing to identify duplicate image files across training and testing datasets.

5. Explainable AI – Grad-CAM

Generates visual heatmaps to highlight image regions that influence the classification model's predictions.

6. Confidence-Based Prediction Triage

Implements a prediction acceptance mechanism based on:

- Top prediction confidence.🧠 NeuroVision AI
- Explainable Multiclass Brain Tumor Classification Using Deep Learning
- NeuroVision AI is an AI-powered medical imaging research project designed to classify brain MRI scans into 10 different categories using a deep learning-based computer vision architecture.
- The system uses EfficientNetB0 with transfer learning to extract meaningful features from MRI images and perform multiclass classification. Beyond conventional image classification, NeuroVision AI incorporates Explainable AI (XAI), confidence-based prediction validation, and a lightweight language model interpreter to make model outputs more understandable and interpretable.
- The project focuses on addressing limitations in conventional brain tumor classification approaches, including limited classification categories, class imbalance, potential duplicate-image data leakage, and a lack of visual explanations for model predictions.
- 🎯 Project Objectives
- Develop a deep learning model capable of classifying 10 brain MRI categories.
- Implement a balanced dataset to reduce class-related training bias.
- Apply transfer learning using EfficientNetB0.
- Integrate Grad-CAM to visualize regions influencing model predictions.
- Introduce confidence-based triage to identify uncertain predictions.
- Generate structured explanations using a QLoRA-based language model interpreter.
- Develop an interactive interface for MRI classification and result visualization.
- 🚀 Key Features
- 1. Multiclass Brain Tumor Classification
- Uses EfficientNetB0 to classify MRI images into 10 categories, including nine tumor categories and one no-tumor category.
- 2. Transfer Learning
- Implements a two-stage training strategy:
- Stage 1: Train the classification head for up to 30 epochs.
- Stage 2: Fine-tune the top 30 convolutional layers for up to 14 epochs using a lower learning rate.
- Batch normalization layers are frozen during fine-tuning.
- 3. Balanced Dataset
- Uses 6,000 MRI samples distributed equally across 10 categories:
- 500 training images per class.
- 100 testing images per class.
- 4. Data Leakage Verification
- Uses SHA-256 cryptographic hashing to identify duplicate image files across training and testing datasets.
- 5. Explainable AI – Grad-CAM
- Generates visual heatmaps to highlight image regions that influence the classification model's predictions.
- 6. Confidence-Based Prediction Triage
- Implements a prediction acceptance mechanism based on:
- Top prediction confidence.
- Difference between the highest and second-highest prediction scores.
- Configurable confidence and margin thresholds.
- This helps identify uncertain predictions instead of blindly accepting every classification.
- 7. QLoRA-Based Language Model Interpreter
- Integrates Qwen2.5-1.5B-Instruct using 4-bit NF4 quantization and a LoRA adapter.
- The interpreter receives the top three classification predictions and their corresponding scores. It generates structured JSON responses containing plain-language summaries and limitations.
- It does not independently analyze MRI images.
- 8. Interactive Gradio Interface
- Provides an interactive interface for image submission, classification results, Grad-CAM visualization, triage status, and language-model-generated explanations.
- 🧬 Classification Categories
- The model supports the following 10 categories:
- Astrocytoma
- Ependymoma
- Glioma
- Hemangioma
- Meningioma
- Neurocytoma
- No Tumor
- Oligodendroglioma
- Pituitary
- Schwannoma
- 🏗️ System Architecture
- The proposed system consists of three major components:
- Vision Classification Subsystem
- MRI preprocessing.
- EfficientNetB0 feature extraction.
- Multiclass prediction.
- Class probability generation.
- Prediction Validation and Explainability Subsystem
- Confidence threshold evaluation.
- Prediction margin calculation.
- Acceptance or rejection of uncertain predictions.
- Grad-CAM heatmap generation.
- Language Model Interpretation Subsystem
- Receives the top three predictions and scores.
- Processes structured classification information.
- Generates plain-language explanations.
- Reports limitations through structured JSON output.
- 📊 Model Performance
- The trained model was evaluated using 1,000 MRI test images.
- ￼
- Additional Results
- Neurocytoma F1-score: 94.9%.
- No Tumor F1-score: 92.2%.
- Pituitary recall: 99%.
- Schwannoma recall: 95%.
- Neurocytoma recall: 94%.
- 🛠️ Technologies and Frameworks
- Python
- TensorFlow / Keras
- EfficientNetB0
- Convolutional Neural Networks
- Transfer Learning
- Grad-CAM
- Qwen2.5-1.5B-Instruct
- QLoRA
- LoRA
- Hugging Face
- Google Colab
- Gradio
- NumPy
- OpenCV
- 🔬 Research Contribution
- NeuroVision AI explores an integrated approach to multiclass brain MRI classification by combining deep learning-based visual recognition, explainability, uncertainty-aware prediction validation, and language-model-based interpretation.
- Rather than providing only a predicted tumor category, the system aims to provide additional information about the model's visual focus, prediction confidence, and possible limitations.
- ⚠️ Limitations and Disclaimer
- NeuroVision AI is an academic research prototype. Its reported performance is based on the experimental test dataset and does not establish clinical validity or generalization to real-world patient populations.
- The system is not intended to replace radiologists, medical professionals, or established clinical diagnostic procedures.
- 👨‍💻 Author
- Aryan Negi
- Deep Learning | Artificial Intelligence | Robotics Research
- 📜 License
- Add an appropriate open-source license before distributing the project.
- Difference between the highest and second-highest prediction scores.
- Configurable confidence and margin thresholds.

This helps identify uncertain predictions instead of blindly accepting every classification.

7. QLoRA-Based Language Model Interpreter

Integrates Qwen2.5-1.5B-Instruct using 4-bit NF4 quantization and a LoRA adapter.

The interpreter receives the top three classification predictions and their corresponding scores. It generates structured JSON responses containing plain-language summaries and limitations.

It does not independently analyze MRI images.

8. Interactive Gradio Interface

Provides an interactive interface for image submission, classification results, Grad-CAM visualization, triage status, and language-model-generated explanations.

🧬 Classification Categories

The model supports the following 10 categories:

1. Astrocytoma
2. Ependymoma
3. Glioma
4. Hemangioma
5. Meningioma
6. Neurocytoma
7. No Tumor
8. Oligodendroglioma
9. Pituitary
10. Schwannoma

🏗️ System Architecture

The proposed system consists of three major components:

Vision Classification Subsystem

- MRI preprocessing.
- EfficientNetB0 feature extraction.
- Multiclass prediction.
- Class probability generation.

Prediction Validation and Explainability Subsystem

- Confidence threshold evaluation.
- Prediction margin calculation.
- Acceptance or rejection of uncertain predictions.
- Grad-CAM heatmap generation.

Language Model Interpretation Subsystem

- Receives the top three predictions and scores.
- Processes structured classification information.
- Generates plain-language explanations.
- Reports limitations through structured JSON output.

📊 Model Performance

The trained model was evaluated using 1,000 MRI test images.

Evaluation Metric| Reported Result
Overall Accuracy| 85%
Correct Predictions| 850
Incorrect Predictions| 150
Testing Samples| 1,000
Classification Categories| 10
Macro ROC-AUC| 0.988

Additional Results

- Neurocytoma F1-score: 94.9%.
- No Tumor F1-score: 92.2%.
- Pituitary recall: 99%.
- Schwannoma recall: 95%.
- Neurocytoma recall: 94%.

🛠️ Technologies and Frameworks

- Python
- TensorFlow / Keras
- EfficientNetB0
- Convolutional Neural Networks
- Transfer Learning
- Grad-CAM
- Qwen2.5-1.5B-Instruct
- QLoRA
- LoRA
- Hugging Face
- Google Colab
- Gradio
- NumPy
- OpenCV

🔬 Research Contribution

NeuroVision AI explores an integrated approach to multiclass brain MRI classification by combining deep learning-based visual recognition, explainability, uncertainty-aware prediction validation, and language-model-based interpretation.

Rather than providing only a predicted tumor category, the system aims to provide additional information about the model's visual focus, prediction confidence, and possible limitations.

⚠️ Limitations and Disclaimer

NeuroVision AI is an academic research prototype. Its reported performance is based on the experimental test dataset and does not establish clinical validity or generalization to real-world patient populations.

The system is not intended to replace radiologists, medical professionals, or established clinical diagnostic procedures.

👨‍💻 Author

Aryan Negi

Deep Learning | Artificial Intelligence | Robotics Research
