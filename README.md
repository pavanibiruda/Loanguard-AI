# LoanGuard AI 💰

**An AI-Powered Loan Risk Assessment and Management System**

LoanGuard AI is a full-stack web application designed to simplify loan risk assessment using Machine Learning. It allows applicants to submit loan applications and receive risk assessments, while loan officers and administrators can manage applications, monitor loan portfolios, and review applicant information through dedicated dashboards.

The system combines Machine Learning, data preprocessing, feature engineering, and role-based access control to support more informed loan assessment decisions.

## 🚀 Features

- **AI-Based Loan Risk Prediction:** Evaluates loan applications using trained Machine Learning models.
- **Loan Application Management:** Allows applicants to submit and track loan applications.
- **Risk Classification:** Categorizes applications into Approve, Manual Review, or Reject based on configured decision thresholds.
- **Role-Based Authentication:** Separate access for Applicants, Loan Officers, and Administrators.
- **Dashboard:** Provides loan portfolio summaries and application statistics.
- **Application History:** Allows authorized users to view and search application records.
- **Feature Engineering:** Derives additional financial indicators from applicant information.
- **Recommendation Support:** Includes a recommendation module for providing relevant suggestions.
- **CSV Export:** Supports exporting application information.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Machine Learning | Scikit-learn, XGBoost |
| Data Processing | Pandas, NumPy |
| Database | SQLite |
| ORM | SQLAlchemy |
| Authentication | ItsDangerous, PBKDF2-HMAC-SHA256 |
| Server | Uvicorn |

## 🧠 Machine Learning

LoanGuard AI includes two versions of its Machine Learning pipeline.

### Version 1 (V1)

The initial pipeline compares multiple classification algorithms:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

It includes model evaluation and selection based on ROC-AUC.

### Version 2 (V2)

The updated pipeline includes separate dataset generation and model training scripts.

The current application prediction module uses the V2 trained model.

### Model Files

| File | Description |
|---|---|
| `loan_model.pkl` | V1 trained model |
| `loan_model_v2.pkl` | V2 trained model used by the application |
| `model_metrics.json` | V1 evaluation metrics |
| `model_metrics_v2.json` | V2 evaluation metrics |
| `predict.py` | Feature engineering and prediction logic |
| `train_model.py` | V1 model training script |
| `train_model_v2.py` | V2 model training script |
| `generate_dataset_v2.py` | V2 dataset generation script |

### Dataset Files

The project includes the following datasets:

- `LoanGuard_Preprocessed_Dataset.csv`
- `LoanGuard_AI_Final_Preprocessed_Dataset_v2.csv`

The datasets are stored in the `data/` directory. Additional processed dataset files are included in the project root for the training pipeline.

## ⚙️ How It Works

1. **Applicant Registration:** Users register and log in to the application.
2. **Loan Application:** Applicants enter their financial and personal information.
3. **Data Processing:** The system processes the submitted information and derives relevant financial features.
4. **Risk Prediction:** The trained Machine Learning model evaluates the application.
5. **Decision Classification:** The predicted risk is mapped to an approval category using configured business rules.
6. **Dashboard Management:** Loan officers and administrators can review application records and portfolio information.

### Decision Policy

The application uses configured probability thresholds:

| Predicted Default Probability | Decision |
|---|---|
| Below 25% | Approve |
| 25% to below 50% | Manual Review |
| 50% or above | Reject |

These thresholds are business rules defined in the prediction logic and can be adjusted independently of model training.

## 📁 Project Structure

```text
LoanGuard-AI/
│
├── app/
│   ├── main.py
│   ├── auth.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   │
│   ├── ml/
│   │   ├── train_model.py
│   │   ├── predict.py
│   │   ├── loan_model.pkl
│   │   ├── loan_model_v2.pkl
│   │   ├── model_metrics.json
│   │   └── model_metrics_v2.json
│   │
│   ├── recommendations/
│   └── routers/
│
├── data/
│   ├── LoanGuard_Preprocessed_Dataset.csv
│   └── LoanGuard_AI_Final_Preprocessed_Dataset_v2.csv
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── apply.html
│   ├── result.html
│   ├── dashboard.html
│   ├── history.html
│   ├── css/
│   └── js/
│
├── ml_v2_training/
│   ├── generate_dataset_v2.py
│   └── train_model_v2.py
│
├── migrate_category_fields.py
├── migrate_recommendations.py
├── migrate_student_fields.py
├── seed.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/pavanibiruda/Loanguard-AI.git
cd Loanguard-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python -m uvicorn app.main:app --reload
```

### 6. Open in Browser

Visit:

```text
http://127.0.0.1:8000
```

The application uses the included V2 trained model. Database initialization and other setup requirements should follow the application's configuration.

## 🔐 User Roles

The application supports three user roles:

| Role | Access |
|---|---|
| Applicant | Submit and view personal loan applications |
| Loan Officer | Review applications and access portfolio information |
| Administrator | Access administrative and portfolio management features |

## 🔮 Future Enhancements

- Integration with external credit bureau APIs.
- Improved model explainability and feature importance visualization.
- PDF report generation.
- Email notifications for application status updates.
- Enhanced data security and authentication.
- Deployment to a cloud platform.
- Improved model evaluation using additional real-world datasets.

## 🎯 Project Objective

The main objective of LoanGuard AI is to demonstrate how Machine Learning can be integrated into a loan assessment workflow to support risk analysis, application management, and decision-making.

**Note:** This project is an academic demonstration system. Its predictions are not a substitute for professional financial assessment or actual lending decisions.

## 👩‍💻 Contributors

This project was developed collaboratively by:

1. **Biruda Purnima Pavani Ganga**
2. **Madduri Sri Lakshmi Saranya**
3. **Aatla Pavani**
4. **Mynampudi Sri Udaya Chandrika**

## 📄 License

This project is developed for academic and educational purposes.

---

⭐ If you find this project interesting, consider giving the repository a star!