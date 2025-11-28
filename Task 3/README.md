# Task 3 – Machine Learning Model for User Activity Anomaly Detection

This task implements a machine learning model that distinguishes between **normal** and **unusual** user activities.

The model is designed as a simplified example of a **User and Entity Behavior Analytics (UEBA)** component in a 
cybersecurity system. It uses structured features derived from user sessions, such as login behavior, file access, 
network usage and time of day.

---

## 1. Dataset Description

The dataset is synthetic but designed to resemble real-world security telemetry. It is stored in `dataset.csv` and 
contains the following columns:

- `failed_logins` – number of failed login attempts in a session.
- `successful_logins` – number of successful logins.
- `files_accessed_sensitive` – number of sensitive or confidential files accessed.
- `files_accessed_public` – number of public or non-sensitive files accessed.
- `bytes_sent` – amount of data sent (in bytes) during the session.
- `bytes_received` – amount of data received (in bytes) during the session.
- `hour_of_day` – hour at which the activity took place (0–23).
- `is_admin_session` – 1 if the session belongs to an administrative account, 0 otherwise.
- `label` – ground-truth class label: `0` for normal activity, `1` for unusual (potentially suspicious) activity.

The labels are generated using simple rules that mark sessions as unusual when there is a combination of atypical 
behavior (for example, many failed logins, large data transfers, late-night activity, and admin sessions touching 
sensitive files).

---

## 2. Model Description

The chosen model is a **Random Forest classifier**, which is an ensemble of decision trees. It is well-suited for 
tabular security data because:

- It handles non-linear relationships and feature interactions.
- It is robust to outliers and noisy features.
- It provides reasonable performance without heavy hyperparameter tuning.

The script `model_training.py` performs the following steps:

1. Loads `dataset.csv` using pandas.
2. Splits the data into training and test sets (75% / 25%) with stratified sampling.
3. Trains a `RandomForestClassifier` using the training data.
4. Evaluates the model on the test data using:
   - **Classification report** (precision, recall, F1-score, support).
   - **Confusion matrix**.
5. Saves a confusion matrix plot as `confusion_matrix.png` in the same folder.

---

## 3. Requirements

You can install the core dependencies with:

```bash
pip install scikit-learn pandas matplotlib seaborn
```

(You may already have some of these packages installed from previous tasks.)

---

## 4. How to Run the Model

1. Make sure the current working directory is the `task_3` folder that contains:
   - `dataset.csv`
   - `model_training.py`
   - `README.md`

2. Run the training and evaluation script:

```bash
python model_training.py
```

On Windows with multiple Python versions, you may prefer:

```bash
py -3.12 model_training.py
```

3. Observe the printed **classification report** and **confusion matrix** in the terminal.

4. Open the generated image file:

- `confusion_matrix.png` – a heatmap visualization of the confusion matrix.

This helps you quickly see how many normal and unusual sessions were classified correctly or incorrectly.

---

## 5. Interpreting the Results

- **High recall for label 1 (unusual)** means the model catches most of the suspicious sessions.
- **High precision for label 1** means that when the model flags a session as unusual, it is often correct.
- The confusion matrix shows four basic outcomes:
  - True Normal (TN)
  - False Positive (FP) – normal session flagged as unusual
  - False Negative (FN) – unusual session missed
  - True Unusual (TP)

In a security setting, reducing **false negatives** is often more important, because missed attacks can be critical.

---

## 6. Possible Extensions

To make the project more realistic, you could:

- Add features such as geographic location, device type or authentication method.
- Use time-series models (e.g., LSTM or Transformer) to model sequences of events for each user.
- Apply unsupervised methods (Isolation Forest, autoencoders) to detect anomalies without explicit labels.
- Integrate the model into a real-time pipeline to score live sessions or log streams.

These extensions would turn this exercise into a more complete UEBA/IDS component within a cybersecurity platform.
