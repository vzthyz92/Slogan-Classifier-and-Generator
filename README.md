# AI Slogan Generator and Industry Classifier

## Overview

This project explores the application of Deep Learning and Natural Language Processing (NLP) techniques to marketing slogan analysis. Using TensorFlow, Keras, and spaCy, two neural network models were developed:

1. **Slogan Generator** – Generates new marketing slogans based on a selected industry.
2. **Industry Classifier** – Predicts the industry category associated with a slogan.

The project demonstrates text preprocessing, sequence modeling, text generation, and multi-class classification using Long Short-Term Memory (LSTM) networks.

---

## Features

### Text Preprocessing
- Converts text to lowercase
- Removes punctuation
- Tokenizes text using spaCy
- Creates clean training data for neural networks

### Slogan Generator
- Generates industry-specific slogans
- Uses sequential text prediction
- Learns language patterns from existing slogans
- Built with stacked LSTM layers

### Industry Classifier
- Classifies slogans into industry categories
- Uses deep learning for text classification
- Supports multi-class predictions
- Evaluates performance using test data

---

## Technologies Used

| Technology | Purpose |
|------------|----------|
| Python 3.12 | Programming language |
| TensorFlow / Keras | Deep learning framework |
| spaCy | Natural language processing |
| Pandas | Data manipulation |
| NumPy | Numerical computing |
| Scikit-learn | Dataset splitting and evaluation |
| Jupyter Notebook | Development environment |

---

## Dataset

The project uses a dataset containing:

- Marketing slogans
- Corresponding industry labels

Example:

| Industry | Slogan |
|-----------|---------|
| Internet | Connecting the world |
| Technology | Innovation for tomorrow |
| Healthcare | Caring for life |

Missing values are removed before training to ensure data quality.

---

## Project Workflow

```text
Load Dataset
      ↓
Text Preprocessing
      ↓
Tokenization
      ↓
Sequence Creation
      ↓
Train Slogan Generator
      ↓
Generate New Slogans
      ↓
Train Industry Classifier
      ↓
Predict Industry Categories
```

---

## Model Architecture

### Slogan Generator

```text
Embedding Layer
        ↓
LSTM (150 Units)
        ↓
LSTM (100 Units)
        ↓
Dense Softmax Output Layer
```

Purpose:
- Predict the next word in a slogan sequence
- Generate complete slogans from a seed industry term

---

### Industry Classifier

```text
Embedding Layer
        ↓
LSTM (150 Units)
        ↓
LSTM (100 Units)
        ↓
Dense Softmax Output Layer
```

Purpose:
- Learn relationships between slogan text and industry categories
- Predict the most likely industry for unseen slogans

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/ai-slogan-generator.git
cd ai-slogan-generator
```

### Install Dependencies

```bash
pip install pandas numpy tensorflow spacy scikit-learn
```

### Install spaCy Language Model

```bash
python -m spacy download en_core_web_sm
```

---

## Usage

### Run the Notebook

```bash
jupyter notebook
```

Open the notebook and run all cells sequentially.

---

## Example

### Generate a Slogan

```python
industry = "internet"
generated_slogan = generate_slogan(industry)
print(generated_slogan)
```

### Classify a Slogan

```python
predicted_industry = classify_slogan(
    "Connecting businesses around the world"
)

print(predicted_industry)
```

---

## Learning Outcomes

This project demonstrates:

- Natural Language Processing (NLP)
- Text preprocessing techniques
- Tokenization and sequence generation
- Deep learning with LSTM networks
- Text generation
- Multi-class text classification
- Model training and evaluation
- Working with TensorFlow and Keras

---

## Future Improvements

- Implement attention mechanisms
- Experiment with GRU and Transformer models
- Improve slogan generation quality
- Add beam search decoding
- Deploy as a web application
- Create a graphical user interface
- Perform hyperparameter tuning

---

## Repository Structure

```text
project/
│
├── slogan-valid.csv
├── slogan_generator.ipynb
├── README.md
│
├── Models
│   ├── Slogan Generator
│   └── Industry Classifier
│
└── Data Processing
    ├── Tokenization
    ├── Padding
    └── Text Cleaning
```

---

## Results

The trained models successfully:

- Generated industry-specific marketing slogans
- Classified slogans into their corresponding industries
- Demonstrated the effectiveness of LSTM-based sequence modeling for NLP tasks

Model performance was evaluated using a train-test split and classification accuracy metrics.

---

## License

This project was created for educational and portfolio purposes.
