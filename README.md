# FIFA Player Rating Predictor ⚽

Machine Learning project that predicts FIFA player overall ratings using Random Forest Regression trained on the FIFA 21 messy raw dataset.

---

## 📌 Project Overview

This project predicts the Overall Rating (OVA) of FIFA players using machine learning techniques based on player attributes such as:

- Age
- Pace (PAC)
- Shooting (SHO)
- Passing (PAS)
- Dribbling (DRI)
- Defending (DEF)
- Physicality (PHY)
- Potential (POT)

The final model was deployed using Hugging Face Spaces with a Gradio interface for real-time predictions.

---

## 📊 Dataset

- Dataset Source: https://www.kaggle.com/datasets/utsab5740/fifa-messy-raw-data
- Total Records: 18,979 players
- Features Used: 8
- Target Variable: Overall Rating (OVA)

---

## 🤖 Machine Learning Models Used

| Model | Performance |
|---|---|
| Linear Regression | Weak baseline |
| Decision Tree Regressor | Better performance |
| Random Forest Regressor | Best model |

---

## 🏆 Final Model Performance

- R² Score: 0.9891
- Mean Absolute Error (MAE): 0.74

The Random Forest Regressor achieved the best accuracy and generalization performance.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Gradio
- Jupyter Notebook

---

## 🚀 Deployment

Hugging Face Demo:

https://huggingface.co/spaces/Manush2807/fifa-rating-predictor

---
## 📸 Application Preview

![FIFA Predictor UI](images/ui_demo.png)

## 📒 Kaggle Notebook

https://www.kaggle.com/code/manushpatel28/notebookb92696b28e

---

## 📂 Project Structure

```bash
fifa-player-rating-predictor/
│
├── dataset/
├── notebook/
├── report/
├── images/
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ▶️ How to Run

1. Clone the repository
2. Install requirements
3. Open the notebook
4. Run all cells

```bash
pip install -r requirements.txt
```

---

## 🔮 Future Improvements

- Deep learning implementation
- Position-specific prediction models
- Real-time API integration
- Advanced feature engineering

---

## 👨‍💻 Author

Patel Manush

B.Tech CSE (Cyber Security)  
Karnavati University
