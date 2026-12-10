# 🧠 Next Word Prediction — LSTM

A Streamlit web app that predicts the **next word** of a sentence using an **LSTM** language model trained on a dataset of famous quotes.

## How It Works

1. A Keras `Tokenizer` maps each word in the quotes dataset to an integer ID.
2. The LSTM model was trained on n-gram sequences built from the quotes: given the words so far, predict the word that comes next.
3. In the app, your text is tokenised, left-padded to the model's input length, and the word with the highest predicted probability is returned.

**Example:** type *"The world as we have"* → the model suggests the next word.

## Dataset

`qoute_dataset.csv` contains roughly **3,000 quotes** with their authors (Albert Einstein, J.K. Rowling, Jane Austen and many more).

## Tech Stack

Python · TensorFlow / Keras (LSTM) · Streamlit · NumPy

## Project Structure

```
├── app.py               # Streamlit app
├── lstm_model.h5        # Trained LSTM model
├── tokenizer.pkl        # Fitted Keras tokenizer
├── max_len.pkl          # Sequence length used during training
└── qoute_dataset.csv    # Quotes used for training
```

## Run It

```bash
git clone https://github.com/Ishitbarman/Next_Word_Prediction-LSTM-.git
cd Next_Word_Prediction-LSTM-
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install tensorflow streamlit numpy
streamlit run app.py
```

Then open http://localhost:8501.

## Limitations

- The model only knows words that appear in the quotes dataset; unknown words are ignored.
- It predicts one word at a time, always choosing the most likely one.
