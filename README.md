# Arabic Article Classification Using AraT5

## Overview

This project aims to automatically classify Arabic articles into nine main categories using the pre-trained AraT5 language model.

It follows a supervised learning approach and applies Transfer Learning by fine-tuning AraT5 on a custom Arabic article dataset.

The project covers dataset preparation, Arabic text preprocessing, model fine-tuning, performance evaluation, and inference.

## Project Objectives

- Develop an automated Arabic article classification system.
- Fine-tune the AraT5 pre-trained language model.
- Classify Arabic articles into nine main categories.
- Evaluate the model using standard classification metrics.
- Analyze the performance of each category.

## Dataset

The dataset contains **95,832 Arabic articles** distributed across nine main categories.

### Dataset Distribution

| Category | Number of Articles |
|---|---:|
| Society and Culture | 19,931 |
| Health and Wellness | 16,195 |
| Education and Development | 13,786 |
| Islamic Studies | 12,210 |
| Travel and Geography | 11,828 |
| Home and Cooking | 7,019 |
| Science and Nature | 6,002 |
| Finance and Business | 5,635 |
| Technology | 3,226 |
| **Total** | **95,832** |

### Dataset Download

The dataset is hosted on Google Drive.

**[Download Arabic Article Classification Dataset](https://drive.google.com/drive/folders/1sorTQ_I_4dJ8zpPJ9_l5vWVKRLA_qpiZ?usp=sharing)**

Download the following file:

`dataset_9_classes_over_95k.json`

### Dataset Fields

The dataset contains the following columns:

- `القسم الرئيسي`: Main category (classification target).
- `القسم الفرعي`: Subcategory.
- `عنوان المقال`: Article title.
- `رابط المقال`: Original article URL.
- `cleaned_content`: Preprocessed article text (model input).

## Data Preprocessing

The dataset was prepared using an Arabic text preprocessing pipeline:

- Removing HTML tags and URLs.
- Removing unnecessary website boilerplate text.
- Removing Arabic diacritics and Tatweel.
- Normalizing Arabic characters.
- Removing unwanted numbers and symbols.
- Removing duplicate and missing records.
- Filtering out articles containing fewer than 15 words.

## Model

The project uses **AraT5**, a pre-trained Arabic language model.

Transfer Learning is applied to adapt the model to the Arabic article classification task.

The classification task can be implemented using either of the following approaches:

1. **Sequence-to-Sequence Classification:** The model receives an article and generates its predicted category as text.
2. **Encoder-Based Classification:** The AraT5 encoder is combined with a classification head to predict one of the nine categories.

The exact architecture and training configuration should match the implementation used in the project notebook and saved model.

## Fine-Tuned Model Weights

The trained model files are hosted separately on Google Drive.

**[Download Fine-Tuned AraT5 Model Weights](https://drive.google.com/drive/folders/16z8UBtURKtg0BJGV3VskK5er5F1OIKrO?usp=sharing)**

These files are intended for loading the fine-tuned model and performing predictions on new Arabic articles.

**Important:** The model architecture, configuration, tokenizer, and saved weights must be compatible. Download all required model files provided in the folder.

## Technology Stack

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Scikit-learn
- Pandas
- NumPy
- Google Colab

## How to Run

The experiments are designed to run on Google Colab with GPU acceleration.

### 1. Open Google Colab

Visit [Google Colab](https://colab.research.google.com/) and open the project notebook.

### 2. Enable GPU

Select:

`Runtime → Change runtime type → T4 GPU`

Or select another available GPU.

### 3. Install Dependencies

Run the following command:

```python
!pip install -q transformers datasets accelerate sentencepiece scikit-learn pandas numpy
```

### 4. Download the Dataset

Download `dataset_9_classes_over_95k.json` from the following link:

[Download Dataset](https://drive.google.com/drive/folders/1sorTQ_I_4dJ8zpPJ9_l5vWVKRLA_qpiZ?usp=sharing)

Upload the file to your Colab session or place it in your mounted Google Drive.

### 5. Load the Dataset

If the file is uploaded directly to Colab, use:

```python
import pandas as pd

DATASET_PATH = "/content/dataset_9_classes_over_95k.json"

df = pd.read_json(DATASET_PATH)

print("Dataset shape:", df.shape)
print(df.head())
```

Expected dataset shape:

```text
(95832, 5)
```

### 6. Prepare the Data

- Use `cleaned_content` as the input text.
- Use `القسم الرئيسي` as the target label.
- Split the dataset into training, validation, and test sets.
- Tokenize the articles using the selected AraT5 tokenizer.

### 7. Fine-Tune AraT5

Run the model training cells in the project notebook to fine-tune the pre-trained AraT5 model on the prepared dataset.

### 8. Evaluate the Model

Evaluate the trained model using:

- Accuracy
- Macro F1-score
- Weighted F1-score
- Precision and Recall per class
- Confusion Matrix

### 9. Load the Fine-Tuned Model

Download the model files from the Google Drive model weights link.

Load the model using the corresponding AraT5 architecture, configuration, and tokenizer to perform inference on new Arabic articles.

## Evaluation Metrics

The model is evaluated using standard classification metrics.

Macro F1-score is particularly important because the dataset has an imbalanced class distribution. It gives equal importance to all nine categories regardless of their sample counts.

## Project Workflow

1. Arabic article collection and scraping.
2. Category unification.
3. Arabic text preprocessing.
4. Dataset preparation.
5. Dataset splitting.
6. AraT5 tokenization.
7. Model fine-tuning.
8. Model evaluation.
9. Inference on new articles.

## Project Status

- [x] Article scraping.
- [x] Category unification.
- [x] Arabic text preprocessing.
- [x] Dataset preparation.
- [x] Model fine-tuning.
- [x] Model evaluation.
- [x] Inference implementation.

## Future Work

- Optimize model hyperparameters.
- Improve classification performance on minority classes.
- Compare different AraT5 classification approaches.
- Develop a user interface for Arabic article classification.

## Author

Arabic Article Classification Using AraT5

## License

A suitable license can be added according to the dataset usage permissions and project distribution requirements.

## Note

The dataset and fine-tuned model weights are hosted separately on Google Drive and are not included in this GitHub repository.

Please respect the original sources' copyright and applicable terms of use when accessing or redistributing the dataset.
