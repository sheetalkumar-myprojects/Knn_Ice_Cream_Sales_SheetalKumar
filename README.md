Abstract
This study explores the application of the K-Nearest Neighbors (KNN) algorithm in predicting ice cream sales based on weather conditions and temporal factors. By using a simulated summer-themed dataset containing features such as temperature, humidity, day type, location, and holiday, the model classifies whether sales will be high or low. The model achieved a prediction accuracy of approximately 63%. Visualizations such as confusion matrices and feature-based box plots support the evaluation.
Introduction
Predicting ice cream sales during summer can significantly benefit retailers and vendors. This project applies machine learning techniques to a structured dataset reflecting realistic summer scenarios. We employ the K-Nearest Neighbors (KNN) algorithm due to its simplicity and effectiveness in classification tasks.
Dataset Description
The dataset contains 150 records with the following features: temperature (°C), humidity (%), day type (Weekend/Weekday), location (e.g., Beach, Park), and holiday indicator (Yes/No). The target variable is 'sales', categorized as 'High' or 'Low'. All categorical features were label-encoded for model compatibility.
Methodology
The data was split into training and testing sets using an 80-20 ratio. Feature values were standardized using StandardScaler. A KNN classifier with k=3 was trained on the scaled data. Performance was evaluated using accuracy score, classification report, and confusion matrix.
Results
The model achieved an accuracy of 63.33%. Precision and recall metrics showed a stronger prediction rate for the 'Low' sales class, indicating potential data imbalance or feature influence. Confusion matrix heatmaps and feature-based boxplots (temperature and humidity) were used to interpret the model output.
Discussion
KNN performed moderately well on this dataset. It showed strengths in identifying low sales scenarios but some confusion in high-sales predictions. This may be attributed to overlapping feature distributions or limited data size.
Conclusion and Future Work
The project successfully demonstrates a basic yet interpretable use of KNN in a summer business context. Future enhancements could include incorporating time of day, regional demographics, and larger datasets. Model optimization with hyperparameter tuning and testing alternative algorithms (e.g., Random Forest, SVM) are suggested for improving performance.
<img width="468" height="628" alt="image" src="https://github.com/user-attachments/assets/a403ad91-d7f1-43b2-b8ac-5ac8a2720d49" />
