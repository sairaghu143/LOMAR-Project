# LOMAR – A Local Defence Against Poisoning Attacks in Federated Learning

## 📌 Introduction

Federated Learning (FL) is an advanced decentralized Machine Learning approach where multiple client devices collaboratively train a global model without directly sharing their local data. Although FL improves data privacy and reduces centralized data storage risks, it is still vulnerable to poisoning attacks, where malicious clients manipulate training data or model updates to corrupt the global model.

LOMAR (Local Malicious Factor) is a Machine Learning based security framework developed to defend Federated Learning systems against such poisoning attacks. The project focuses on detecting malicious client updates and preventing corrupted models from affecting the global learning process.

---

## 🎯 Project Objective

The primary objective of this project is to improve the security, reliability, and performance of Federated Learning systems by identifying and filtering poisoned client updates before global model aggregation.

---

## ⚙️ Working Principle

The proposed system implements the LoMar algorithm along with Kernel Density Estimation (KDE) techniques to analyze the distribution and variation of client model updates.

### Phase 1 – Local Malicious Factor Analysis

* Model updates received from clients are analyzed using Kernel Density Estimation.
* The similarity between neighboring client updates is measured.
* Malicious updates generally show abnormal variations compared to genuine updates.

### Phase 2 – Threshold-Based Detection

* A statistical threshold is calculated to distinguish malicious and legitimate updates.
* Poisoned client models exceeding the threshold are rejected from the aggregation process.

This approach prevents corrupted updates from affecting the global Federated Learning model and significantly improves system security and prediction accuracy.

---

## 🚀 Key Features

* Detection of malicious client model updates
* Protection against poisoning attacks in Federated Learning
* Kernel Density Estimation (KDE) based anomaly analysis
* Improved global model accuracy and reliability
* Secure collaborative Machine Learning environment
* Evaluation performed using the MNIST dataset

---

## 🛠️ Technologies Used

* Python
* Machine Learning
* Federated Learning
* Kernel Density Estimation (KDE)
* MNIST Dataset

---

## 📂 Dataset

The project uses the MNIST Handwritten Digit Recognition Dataset for evaluating model performance and attack detection capabilities.

---

## 📈 Advantages

* High detection accuracy for poisoned updates
* Improved security in decentralized learning systems
* Better model reliability and performance
* Prevents malicious model aggregation
* Supports privacy-preserving Machine Learning environments

---

## ▶️ Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/sairaghu143/LOMAR-Project.git
```

### Step 2: Navigate to Project Directory

```bash
cd LOMAR-Project
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Project

```bash
python main.py
```

---

## 📊 Project Outcome

The LOMAR framework successfully detects poisoned client updates and enhances the security of Federated Learning systems. By filtering malicious updates before aggregation, the project minimizes the impact of poisoning attacks and improves overall model accuracy, robustness, and trustworthiness.

---

## 👨‍💻 Author

**Paritala Sai Raghu**

