#  Sampling  



## 🔸 Project Overview  
  

In real-world machine learning applications, datasets are often **highly imbalanced**, which can severely impact model performance.  
This project focuses on analyzing the effect of **probabilistic sampling techniques** on different machine learning models using a **credit card fraud detection dataset**.

The study evaluates how sampling influences accuracy and model stability through both numerical results and visual analysis.

---

## ▫️ Dataset Description  


- Binary classification dataset (Fraud / Non-Fraud)  
- Highly imbalanced class distribution  
- Numeric, PCA-transformed features  

---

##  🔺Sampling Techniques Used  


The following five probabilistic sampling techniques were implemented:

1. **Simple Random Sampling (SRS)**  
2. **Systematic Sampling**  
3. **Stratified Sampling**  
4. **Cluster Sampling**  
5. **Bootstrap Sampling**

---

## ▫️ Machine Learning Models   

Five supervised learning models were trained on each sampled dataset:

- **M1:** Logistic Regression  
- **M2:** Decision Tree  
- **M3:** Random Forest  
- **M4:** K-Nearest Neighbors (KNN)  
- **M5:** Support Vector Machine (SVM)

---

## ➝ Methodology  


1. Load and explore the imbalanced dataset  
2. Perform stratified train-test split  
3. Apply feature scaling using StandardScaler  
4. Generate five different sampled training datasets  
5. Train five machine learning models on each sample  
6. Evaluate performance using accuracy score  
7. Visualize results using plots and graphs  

---

##  » Visual Analysis and Plots  


### 🔹 Plot 1: Original Class Distribution  
<img width="1622" height="1161" alt="01_original_class_distribution" src="https://github.com/user-attachments/assets/edfb4a0a-559a-402e-a793-d603c3d683f4" />



This plot highlights the severe imbalance present in the original dataset between fraud and non-fraud transactions.



---

### 🔹 Plot 2: Class Distribution After Sampling  
<img width="5970" height="1165" alt="02_class_distribution_after_sampling" src="https://github.com/user-attachments/assets/f39b9322-5d17-4360-a43c-71d892458010" />


This visualization compares how each sampling technique modifies the class distribution.



---

### 🔹 Plot 3: Accuracy Comparison (Sampling-wise)  
<img width="1715" height="1793" alt="03_accuracy_sampling_wise" src="https://github.com/user-attachments/assets/c5dc65bb-e446-4b50-bb92-92e4c0858542" />


This bar plot shows how different sampling techniques affect the accuracy of various machine learning models.



---

### 🔹 Plot 4: Accuracy Comparison (Model-wise)  
<img width="1715" height="1703" alt="04_accuracy_model_wise" src="https://github.com/user-attachments/assets/5e3ff0a8-33c2-4e40-af29-7a77dc5d996f" />

This plot compares the performance of machine learning models across all sampling methods.




---

### 🔹 Plot 5: Accuracy Heatmap (Model × Sampling)  
<img width="2600" height="2011" alt="05_accuracy_heatmap" src="https://github.com/user-attachments/assets/a3dff8de-8895-4888-9b45-7f71ba3d35b6" />


The heatmap provides a clear visual representation of the best-performing combinations of models and sampling techniques.



---

### 🔹 Plot 6: Accuracy Trend Line Plot  
<img width="1870" height="1362" alt="06_accuracy_trend_lineplot" src="https://github.com/user-attachments/assets/768d1bb5-02d3-49fa-8e0f-85dea84d4a69" />
  

This line plot illustrates accuracy trends across sampling techniques for each model.



---

## ➤ Observations and Discussion  


- Simple Random Sampling provided stable and high accuracy for most models  
- Bootstrap Sampling performed best with Decision Tree due to reduced variance  
- Stratified Sampling preserved class proportions effectively  
- Cluster and Systematic Sampling showed fluctuations due to minority class loss  
- Advanced sampling techniques are not always superior; performance depends on model behavior  

---

##  ▪ Conclusion  


This study demonstrates that the effectiveness of a sampling technique depends on both the dataset structure and the machine learning model used.  
Visual and quantitative analysis confirms that simpler probabilistic sampling methods can outperform complex techniques in certain scenarios.

---

## ▹ Tools and Technologies  


- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  

---

✔️ **Project successfully demonstrates the importance of sampling in handling imbalanced datasets through practical implementation and visual analysis.**
