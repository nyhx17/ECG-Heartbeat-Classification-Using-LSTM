# ECG Heartbeat Classification Using LSTM

## 1. Introduction

Electrocardiogram (ECG) signals are used to record the electrical activity of the heart. Analyzing ECG signals can help identify different types of heartbeats and detect abnormal patterns.

In this project, a Long Short-Term Memory (LSTM) neural network is implemented to classify ECG heartbeat signals into five different categories. LSTM is a type of Recurrent Neural Network (RNN) that can learn sequential patterns in data.

The main objective of this project is to demonstrate how an LSTM model can be used for ECG heartbeat classification using Python and TensorFlow in Google Colab.

This project is intended for educational purposes and is not designed to provide medical diagnoses.

## 2. Case Description

The problem addressed in this project is the classification of ECG heartbeat signals.

Each ECG heartbeat contains a sequence of numerical measurements. Different heartbeat categories may have different signal patterns. Therefore, a model that can learn sequential information is suitable for this task.

This project uses an LSTM model to analyze the sequence of ECG measurements and predict the corresponding heartbeat category.

**Project Objectives:**
- Understand how LSTM works with sequential data.
- Preprocess ECG heartbeat signals for model training.
- Build and train an LSTM classification model.
- Evaluate the model using classification metrics.
- Analyze the model's predictions using a confusion matrix.

## 3. Data Description

The dataset used in this project is the **ECG Heartbeat Categorization Dataset** from Kaggle.

**Dataset Source:**  
https://www.kaggle.com/datasets/shayanfazeli/heartbeat

The dataset contains ECG heartbeat samples derived from the MIT-BIH Arrhythmia Database.

**Dataset Files:**
- `mitbih_train.csv`: Training dataset containing 87,554 samples.
- `mitbih_test.csv`: Test dataset containing 21,892 samples.

**Dataset Characteristics:**
- Total samples: 109,446
- Number of input features: 187 sequential ECG measurements.
- Number of output classes: 5.
- Each row represents one heartbeat sample.
- The final column represents the heartbeat class label.

**Heartbeat Classes:**

| Label | Class | Description |
|---|---|---|
| 0 | N | Normal |
| 1 | S | Supraventricular ectopic |
| 2 | V | Ventricular ectopic |
| 3 | F | Fusion |
| 4 | Q | Unknown or unclassifiable |

The 187 measurements in each sample are treated as sequential input data for the LSTM model.

## 4. Performance Analysis

The model performance is evaluated using the following metrics:

- **Accuracy:** Measures the overall percentage of correctly classified samples.
- **Precision:** Measures how many predictions for a class are correct.
- **Recall:** Measures how many actual samples of a class are correctly identified.
- **F1-Score:** Combines precision and recall into a single metric.
- **Confusion Matrix:** Shows the number of correct and incorrect predictions for each class.

Because the dataset has an imbalanced class distribution, Macro F1-Score is also considered to evaluate performance across all five classes.

### Model Evaluation Results

| Evaluation Metric | Result |
|---|---|
| Test Accuracy | 0.6049 |
| Macro Precision | 0.3792 |
| Macro Recall | 0.6804 |
| Macro F1-Score | 0.4009 |

### Performance Discussion

The model's performance is evaluated based on its ability to classify all five heartbeat categories. The classification report and confusion matrix are used to identify which classes are predicted correctly and which classes are more difficult for the model to recognize.

## 5. Coding

The project is implemented using Python in Google Colab.

**Libraries Used:**
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## Visualizations

### Class Distribution
![Class Distribution](<images/ECG Class Distribution.png>)

### Example ECG Heartbeat Signals
![ECG Heartbeat Signals](<images/ECG Heartbeat Signals.png>)

### Training History
![Training History](<images/ECG Training History.png>)

### Confusion Matrix
![Confusion Matrix](<images/ECG Confusion Matrix.png>)

**Model Architecture:**

The LSTM model consists of the following layers:

1. Input Layer: Receives ECG sequences with 187 measurements.
2. First LSTM Layer: Learns sequential patterns from the ECG signals.
3. Dropout Layer: Helps reduce overfitting.
4. Second LSTM Layer: Extracts additional sequential features.
5. Dropout Layer: Helps improve model generalization.
6. Dense Layer: Processes the extracted features.
7. Output Layer: Uses Softmax activation to classify the heartbeat into five categories.

**Implementation Steps:**
1. Import the required libraries.
2. Load the ECG heartbeat dataset.
3. Explore and visualize the dataset.
4. Preprocess the ECG signals and labels.
5. Split the training data into training and validation sets.
6. Calculate class weights to address class imbalance.
7. Build the LSTM model.
8. Train the model.
9. Evaluate model performance.
10. Generate a classification report and confusion matrix.

**Google Colab Notebook:**

https://colab.research.google.com/drive/1Z61JCsxlotzkHb99eTbZLi4AMsLXDpGc?usp=sharing

The notebook contains the complete Python implementation, model training process, evaluation results, and visualizations.

## Conclusion

This project demonstrates the implementation of an LSTM neural network for ECG heartbeat classification.

By using 187 sequential ECG measurements from each heartbeat sample, the model learns patterns in the signals and classifies them into five different heartbeat categories: Normal, Supraventricular Ectopic, Ventricular Ectopic, Fusion, and Unknown.

The model performance is evaluated using accuracy, precision, recall, F1-score, and a confusion matrix.

The experiment demonstrates how LSTM can be applied to sequential signal classification problems and how deep learning can be used to recognize patterns in ECG data.

**Note:** The actual evaluation results should be added after completing the model training and testing process.

## Future Improvements

Several improvements could be explored in future experiments:

1. Compare LSTM with traditional RNN and other deep learning architectures.
2. Experiment with different numbers of LSTM units and layers.
3. Apply additional preprocessing techniques to improve ECG signal quality.
4. Explore different methods to handle class imbalance.
5. Experiment with hyperparameter tuning to improve classification performance.
6. Evaluate the model using additional ECG datasets to test its generalization.

---

**Project Type:** ECG Signal Classification  
**Deep Learning Model:** Long Short-Term Memory (LSTM)  
**Dataset:** ECG Heartbeat Categorization Dataset  
**Dataset Source:** Kaggle  
**Environment:** Google Colab  
**Framework:** TensorFlow / Keras
