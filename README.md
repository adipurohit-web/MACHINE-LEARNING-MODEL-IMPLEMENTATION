# MACHINE-LEARNING-MODEL-IMPLEMENTATION

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: ADITYA PAREEK

*Intern ID*: CT08DG3420

*DOMAIN*: PYTHON PROGRAMMING

*DURATION*: 8 WEEKS

*MENTOR*: NEELA SANTOSH

---

## 📖 Project Overview
As part of my internship at **Codtech IT Solutions Pvt. Ltd.**, Task 4 involved building a **machine learning classification model** using Python’s scikit-learn library. I chose to implement a **Spam Email Detection System** using the **Naive Bayes algorithm**.  

Spam detection is one of the most popular applications of machine learning in real life. The goal of the project was to classify incoming text messages as either **Spam** or **Ham (Not Spam)** using natural language processing and supervised learning techniques.  

This project helped me understand the **end-to-end workflow of machine learning**, including data preprocessing, feature extraction, model training, evaluation, and result interpretation.  

---

## 🎯 Objectives
1. Load and explore a labeled dataset of text messages.  
2. Preprocess and vectorize text data using **CountVectorizer**.  
3. Split the dataset into training and testing subsets.  
4. Train a **Multinomial Naive Bayes classifier**.  
5. Evaluate the model using standard classification metrics.  
6. Visualize performance using a confusion matrix.  

---

## ⚙️ Implementation Details
Steps I followed:  

1. **Importing Libraries:**  
   Used **Pandas, NumPy, and Scikit-learn** for data handling, ML model building, and evaluation.  

2. **Dataset Loading:**  
   Loaded a publicly available spam dataset containing text messages labeled as “spam” or “ham”.  

3. **Feature Engineering:**  
   Applied **CountVectorizer** from scikit-learn to convert raw text messages into a bag-of-words numeric representation suitable for ML algorithms.  

4. **Train-Test Split:**  
   Divided the dataset into **80% training** and **20% testing** using `train_test_split()`.  

5. **Model Training:**  
   Trained a **Multinomial Naive Bayes classifier** (`MultinomialNB`) on the training data.  

6. **Model Evaluation:**  
   - Used **accuracy_score** to measure overall correctness.  
   - Generated a **confusion matrix** to analyze true/false positives and negatives.  
   - Used **classification_report** to view precision, recall, and F1-score for each class.  

---

## 📊 Sample Outputs
- Example prediction:
- 
  Input: "Congratulations! You have won a free prize."
  
  Output: Spam
  <img width="1242" height="598" alt="Image" src="https://github.com/user-attachments/assets/1f987705-c45e-401e-a19f-e5b52be49332" />

  <img width="1058" height="668" alt="Image" src="https://github.com/user-attachments/assets/c372e042-aed8-4c17-ae29-a7c8c9c4aa6c" />

---

## 🛠️ Technologies and Libraries Used
- **Python**  
- **Pandas** – for data handling  
- **NumPy** – for numerical operations  
- **Scikit-learn** – for ML algorithms and evaluation  
- **Matplotlib / Seaborn** – for visualizing confusion matrix  
- **Jupyter Notebook** – for development and testing  

---

## 📚 Learning Outcomes
This task gave me hands-on experience with:  
- Preprocessing text data for machine learning.  
- Feature extraction with **Bag-of-Words** using CountVectorizer.  
- Training and testing a **Naive Bayes model**.  
- Evaluating models with precision, recall, and F1-score.  
- Understanding confusion matrices and their importance in classification tasks.  

I also learned about the **strengths of Naive Bayes** in text classification tasks, especially with smaller datasets.  

---

## 🙏 Acknowledgment
I thank **Codtech IT Solutions Pvt. Ltd.** and my mentor, **Neela Santhosh Kumar**, for their guidance and support during this task. This project deepened my understanding of **machine learning fundamentals** and gave me the confidence to explore more advanced ML algorithms in the future.  

---

## 📂 How to Run This Project
1. Clone the repository:  
   ```bash
   git clone https://github.com/adipurohit-web/python-internship-task4-ml.git
   cd Task4_ML_Model
2. Install required libraries:
   ```bash
   pip install pandas
   pip install numpy
   pip install scikit-learn
   pip install matplotlib
   pip install seaborn
   pip install jupyter
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook classification_model.ipynb

---

## 📌 Conclusion

This project was an excellent introduction to text classification using machine learning. The Naive Bayes algorithm proved to be effective and efficient for spam detection, achieving high accuracy. The skills gained here will help me as I progress toward more complex machine learning and deep learning projects.
