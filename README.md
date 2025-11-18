# 🇺🇸 US Visa MLOps Pipeline  
End-to-End Machine Learning Pipeline | AWS | Docker | EC2 | ECR | MongoDB | CI/CD  

This project is a **complete production-ready MLOps pipeline** for automating the US Visa Approval Prediction system.  
It follows real-world industry standards including **data engineering, ML pipelines, cloud deployment, DevOps, and CI/CD**.

---

# 🧱 Project Architecture Overview

### 🔹 Data Pipeline
- Data Ingestion from MongoDB  
- Data Validation using schema.yaml  
- Feature Engineering  
- Data Transformation  
- Model Training  
- Model Evaluation  
- Model Pusher to AWS S3  

### 🔹 MLOps Tools
- MLflow (experiment tracking)  
- DVC (data & model versioning)  
- Docker (containerization)  
- GitHub Actions (CI/CD)  
- AWS S3 (artifact store)  
- EC2 (self-hosted runner)  
- ECR (container registry)  

---

# 🗂️ Folder Structure

```
us-visa-mlops-pipeline/
│
├── src/
│   ├── components/
│   ├── data_access/
│   ├── pipeline/
│   ├── entity/
│   ├── cloud_storage/
│   ├── utils/
│   ├── app.py
│   └── demo.py
│
├── notebook/
│   ├── mongoDB_demo.ipynb
│   ├── EDA.ipynb
│   └── Feature_Engineering.ipynb
│
├── constants/
├── static/
├── template/
│
├── dvc.yaml
├── params.yaml
├── Dockerfile
├── requirements.txt
├── .dockerignore
├── .gitignore
└── README.md
```

---

# 🚀 Step-by-Step Workflow

## 1️⃣ Project Initialization
- Run `template.py`  
- Add package imports in `setup.py`  
- Create environment:  
```
conda create -n visa python=3.8 -y
conda activate visa
pip install -r requirements.txt
```

---

## 2️⃣ MongoDB Setup
- Create M0 free cluster  
- Add user  
- Add IP: `0.0.0.0/0`  
- Copy connection string  
- Push Kaggle EasyVisa dataset to MongoDB  

---

## 3️⃣ Logging & Exception Handling
Custom logger + exception classes tested via demo.py.

---

## 4️⃣ Data Pipeline
### Data Ingestion  
MongoDB → JSON → DataFrame → raw data saved  

### Data Validation  
Validate schema, columns, datatypes  

### Data Transformation  
Encoding, scaling, imputation  

### Model Training  
Train ML model + save metrics  

### Model Evaluation  
Compare new vs old model  
Threshold: 0.02  

### Model Pusher  
Push final model to S3 bucket  

---

# ☁️ 5️⃣ AWS Setup

### IAM  
- Create users: `usvisaproject`, `usvisa-user`  
- Attach AdministratorAccess  
- Add credentials to env vars  

### S3  
Create `usvisa-model-mlopsproj`

---

# 🐳 6️⃣ Docker Setup

### Build image  
```
docker build -t usvisa-app .
```

### Run container  
```
docker run -p 8080:8080 usvisa-app
```

---

# 🔄 7️⃣ CI/CD Pipeline (GitHub + EC2 Runner)

- Create EC2 Ubuntu instance  
- Install Docker  
- Add EC2 as a GitHub self-hosted runner  
- Create ECR repo  
- Add Secrets:  
  - AWS_ACCESS_KEY_ID  
  - AWS_SECRET_ACCESS_KEY  
  - AWS_DEFAULT_REGION  
  - ECR_REPO  

Pipeline steps:  
✔ Build → ✔ Push to ECR → ✔ Deploy on EC2

---

# 🌐 8️⃣ Deployment
Open port:
```
8080
```

Access app at:
```
http://<EC2-PUBLIC-IP>:8080
```

---

# 🧪 9️⃣ Training Route
Use:
```
/training
```
to retrain and update model.

---

# 🏁 Final Output
A fully automated MLOps system with:
✔ Data pipeline  
✔ Tracking  
✔ Versioning  
✔ CI/CD  
✔ Cloud deployment  
✔ Automated model updates  
✔ Production-ready API  

---

# 👨‍💻 Author
**Sourit Nandy**  
GitHub: https://github.com/Souritdev  
LinkedIn: https://linkedin.com/in/sourit-nandy-7aa8b6209
