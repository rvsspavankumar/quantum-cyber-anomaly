Quantum–Cyber Anomaly Detection
Intrusion Detection using Classical ML and Quantum Machine Learning (QML)
This project builds a complete Intrusion Detection System (IDS) using both classical machine learning and quantum machine learning methods on the NSL-KDD dataset.
The goal is to compare traditional algorithms like Random Forest and SVM with a Quantum Support Vector Machine (QSVM) built using Qiskit.

Project Highlights
End-to-end preprocessing of NSL-KDD dataset
Feature encoding, scaling, and training/test split
Two strong classical baselines:
✔ Random Forest
✔ RBF-SVM
Quantum pipeline using:
✔ Top-6 most important features
✔ ZZFeatureMap (6 qubits)
✔ FidelityQuantumKernel
✔ QSVC (Quantum SVM)
Visual comparison of metrics across classical & quantum models
Professional project structure & reproducible notebook.

Project Structure :-

QUANTUM-CYBER-ANOMALY/
│
├── data/
│ └── raw/ # NSL-KDD KDDTrain+.txt, KDDTest+.txt
│
├── notebooks/
│ └── 01_eda_baseline.ipynb # Full pipeline: classical + quantum
│
├── reports/
│ └── draft_paper.md
│
├── figures/ # Precision, Recall, F1, Confusion Matrix graphs
│
├── requirements.txt # Python dependencies
├── README.md # Project documentation
└── .gitignore

Classical vs Quantum Results (Summary):-

| Model              | Attack Precision | Attack Recall | Normal Recall | Accuracy |
| ------------------ | ---------------- | ------------- | ------------- | -------- |
| Random Forest      | ~0.97            | ~0.62         | ~0.97         | ~0.77    |
| SVM (RBF)          | ~0.96            | ~0.63         | ~0.96         | ~0.78    |
| **QSVM (6-qubit)** | **0.99**         | ~0.60         | **0.99**      | ~0.7675  |

Interpretation:-
QSVM matches classical accuracy on a much smaller subset
Quantum model shows very high attack precision, almost no false alarms
All models struggle equally with attack recall → dataset difficulty

Visualizations:-
All graphs are stored in figures/:
Precision comparison
Recall comparison
F1-score comparison
Confusion matrices
Each plot compares Random Forest vs SVM vs QSVM.

How to Run

1. Clone the repo
   git clone https://github.com/<your-username>/quantum-cyber-anomaly.git
   cd quantum-cyber-anomaly
2. Create virtual environment
   python3 -m venv qc-anomaly-env
   source qc-anomaly-env/bin/activate
   pip install -r requirements.txt
3. Open Jupyter Notebook
   jupyter notebook
   Run:
   notebooks/01_eda_baseline.ipynb

Future Work:-
Try more quantum feature maps (PauliFeatureMap, RealAmplitudes)
Quantum Kernel Training (QKT)
Time-series intrusion data
Quantum anomaly detection (QAE, VAE)

Author:-
V. R. V. S. S. Pavan Kumar
LinkedIn: www.linkedin.com/in/pavankumar-quantum
Interests: Quantum Computing, Quantum ML, Information Security
