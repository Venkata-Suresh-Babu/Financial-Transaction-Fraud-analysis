# Transaction fraud classification

This project uses logistic regression to flag transactions for review. The [Streamlit demo](https://financial-transaction-fraud-analysis-feyj8rzy2fepapnkmva9hm.streamlit.app/) takes the transaction type, amount and account balances before and after the transfer.

[Analysis PDF](Financial%20Fraud%20analysis%20and%20detection.pdf) · [Training notebook](Fraud%20detection%20analysis.ipynb) · [Streamlit app](fraud_detection.py)

## Evaluating the classifier

Fraud cases are rare in the training data. A useful evaluation asks how many fraudulent transactions the model catches (recall) and how many flagged transactions are actually fraudulent (precision). Overall accuracy alone can obscure both errors.

## Run the demo locally

Use a Python 3.11 environment and keep the saved pipeline beside the application. Only load a serialized model from a source you trust.

```bash
python -m pip install -r requirements.txt
python -m streamlit run fraud_detection.py
```

Use sample balances to explore predictions. The demo uses the saved pipeline. Retraining requires `Fraud detection AIML Dataset.csv`, which is absent from this repository.

## Analysis figures

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0633ed0d-69b3-4240-8b49-517649080326" />

<img width="691" height="531" alt="image" src="https://github.com/user-attachments/assets/7404fe0d-1ed1-46fc-898a-d77b7bf5e125" />

<img width="584" height="516" alt="image" src="https://github.com/user-attachments/assets/fde77bd8-e718-42bb-985d-dd38d920201b" />

<img width="597" height="455" alt="image" src="https://github.com/user-attachments/assets/c1f97231-4021-4403-88ce-2acd961ec6fa" />

<img width="589" height="455" alt="image" src="https://github.com/user-attachments/assets/6adda32a-5e51-48fe-9f59-9ab1dc4c4b9b" />

<img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/dcfd0701-8601-4b95-b263-cbb691e0b099" />

<img width="567" height="455" alt="image" src="https://github.com/user-attachments/assets/6cab0eb7-877f-4664-9207-b0a95ab9b8b8" />

<img width="616" height="537" alt="image" src="https://github.com/user-attachments/assets/1ba4cca4-b381-4a97-9fee-8f8b3c1e74f5" />

### Prediction interface

<img width="738" height="851" alt="image" src="https://github.com/user-attachments/assets/7c788b4e-a9fc-44ce-9299-60f04552a5e4" />
