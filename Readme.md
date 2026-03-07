# 🧠 Generalized Brain MRI Classifier

## 📌 Overview
This project develops a **deep learning–based system for the automatic classification of brain MRI scans across multiple neurological conditions**.

It extends my earlier **Alzheimer’s MRI classifier** into a more generalized model capable of identifying:

- Alzheimer’s disease
- Brain tumors
- Stroke

---

## 💡 Motivation
The inspiration for this project came from watching **Grey’s Anatomy**, where neurology interns struggled to interpret MRI scans.

It highlighted how **AI could assist clinicians by reducing guesswork during early diagnosis**.

While many researchers have tackled medical imaging classifiers, this project represents my own journey of turning:

**Inspiration → Concept → Model Development → Evaluation**

---

## 🧠 Models Used

The following architectures were implemented and compared:

- **Custom CNN** (built from scratch)
- **MobileNetV2 + Dense Layers**
- **ResNet50V2 + Dense Layers**
- **EfficientNetB0 + Dense Layers**

---

## 📊 Results

| Model | Accuracy | F2 Score |
|------|---------|---------|
| Custom CNN | 0.96 | 0.948 |
| MobileNetV2 + Dense | 0.96 | 0.951 |
| ResNet50V2 + Dense | 0.95 | 0.929 |
| EfficientNetB0 + Dense | 0.17 | 0.058 |

**Note:**  
The **EfficientNetB0** model failed to converge effectively on this dataset configuration.  
This highlights how **architecture selection and hyperparameter tuning remain critical for specialized medical imaging tasks**.

---

## ⚠️ Limitations

- The classifier focuses only on **three neurological conditions** due to dataset availability.
- **Model interpretability tools** (e.g., Grad-CAM) were not yet implemented, though they are essential for **clinical trust and explainability**.

---

## 📂 Project Structure

The repository is organized to clearly separate **training, testing, and validation logic**.

```
generalized-brain-mri-classifier/
│
├── train.ipynb        # Model training pipeline
├── test.ipynb         # Model evaluation and visualization
├── validate.py        # Helper functions for metrics and plots
│
├── results/
│   ├── confusion_matrices/
│   └── roc_curves/
│
├── requirements.txt
└── README.md
```

**Description**

- `train.ipynb` — loads datasets and trains the deep learning models  
- `test.ipynb` — loads saved models and generates evaluation metrics and plots  
- `validate.py` — contains custom metric calculations and plotting utilities  
- `results/` — stores confusion matrices, ROC curves, and other generated outputs  

---

## 🚀 Future Work

Planned improvements include:

- Extending classification to **more neurological conditions**
- Adding **interpretability tools** (Grad-CAM, SHAP)
- Deploying the model as a **web-based diagnostic demo**
- Exploring applications in other industries such as:
  - **Flow assurance in oil & gas**
  - **Clean energy monitoring**
  - **Financial anomaly detection**

---

## 📂 How to Run

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/generalized-brain-mri-classifier.git

# Navigate into the project
cd generalized-brain-mri-classifier

# Install dependencies
pip install -r requirements.txt

# 1. Train the models
jupyter notebook train.ipynb

# 2. Evaluate performance and generate plots
jupyter notebook test.ipynb
```

---

## 🙌 Collaboration

I am open to collaboration with researchers and practitioners working in:

- AI for **medical imaging**
- **Energy systems and flow assurance**
- **Clean technology**
- **Fintech analytics**

Teamwork drives innovation — feel free to connect.

---

## 📜 License

This project is licensed under the **MIT License**.
