# Dataset

This project uses the IMDB Movie Review Sentiment Classification dataset, available through `tensorflow.keras.datasets.imdb`.

## Configuration
- Training samples: 5,000
- Testing samples: 1,000
- Vocabulary size: 5,000
- Maximum review length: 200 tokens
- Labels: 0 (Negative), 1 (Positive)

The dataset is automatically downloaded when the notebook is executed. No manual dataset upload is required.

## Results

### Model Comparison
![Model Comparison](results/model_comparison.png)

### Result Files
- [Comparison Results](results/comparison_results.csv)
- [Custom Predictions](results/custom_predictions.csv)
