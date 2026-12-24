# RNN vs LSTM vs GRU: Movie Sentiment Analysis

## Project Overview

This project compares three recurrent neural network architectures
for binary movie review sentiment classification using the IMDB
dataset.

The models are:
- SimpleRNN
- LSTM (Long Short-Term Memory)
- GRU (Gated Recurrent Unit)

All three models are implemented using TensorFlow and Keras and
trained using the same configuration for a fair comparison.

## Dataset

This project uses the IMDB Movie Review Sentiment Classification
dataset, available through `tensorflow.keras.datasets.imdb`.

### Configuration

| Parameter | Value |
|---|---|
| Training samples | 5,000 |
| Testing samples | 1,000 |
| Vocabulary size | 5,000 |
| Maximum review length | 200 tokens |
| Embedding dimension | 64 |
| Recurrent units | 64 |
| Epochs | 3 |
| Batch size | 64 |
| Optimizer | Adam |
| Loss function | Binary Crossentropy |
| Padding | Pre-padding |

### Sentiment Labels

- 0 — Negative
- 1 — Positive

The dataset is automatically downloaded when the notebook is
executed. No manual dataset upload is required.

## Model Architecture

All three models use a similar architecture:

- Embedding layer
- Recurrent layer (SimpleRNN, LSTM or GRU)
- Dense output layer with sigmoid activation

The sigmoid output is used to classify reviews as positive
or negative using a threshold of 0.5.

## Results

### Model Comparison

The following graphs compare validation accuracy across epochs
and training time for the three models.

![Model Comparison](results/model_comparison.png)

### Performance Summary

| Model | Test Accuracy | Test Loss | Training Time (s) | Parameters |
|---|---:|---:|---:|---:|
| SimpleRNN | 74.3% | 0.5284 | 18.07 | 328,321 |
| LSTM | 80.5% | 0.4428 | 36.80 | 353,089 |
| GRU | 79.9% | 0.4465 | 57.42 | 345,025 |

These results are from the saved notebook execution.
Training time and accuracy may vary between runs and environments.

## Key Findings

- LSTM achieved the highest test accuracy of 80.5%.
- GRU achieved a comparable test accuracy of 79.9%.
- SimpleRNN had the shortest training time of 18.07 seconds.
- LSTM achieved the lowest test loss among the three models.
- The gated architectures outperformed SimpleRNN in this run.

## Custom Sentiment Predictions

The notebook also evaluates the trained models on custom
movie review sentences.

The predictions are saved in the custom predictions CSV file.

Some predictions on short custom reviews were inconsistent
across models, highlighting the limitations of this small
training experiment.

## Result Files

- [Comparison Results](results/comparison_results.csv)
- [Custom Predictions](results/custom_predictions.csv)

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Google Colab

## How to Run

1. Open the Jupyter notebook in Google Colab.
2. Run the cells in order.
3. The IMDB dataset will download automatically.
4. The three models will be trained and evaluated.
5. The notebook will generate the results folder containing
   the comparison graph and CSV files.

## Project Structure

    rnn-lstm-gru-sentiment-analysis/
    ├── README.md
    ├── RNN_LSTM_GRU_Movie_Sentiment_Analysis.ipynb
    └── results/
        ├── model_comparison.png
        ├── comparison_results.csv
        └── custom_predictions.csv
