# Week-2-Character-Level-Language-Model
Character-Level Text Generator using a Bigram Language Model and PyTorch.
# Character-Level Text Generator using Bigram Language Model

## Project Overview
This project implements a simple character-level language model using PyTorch. The model learns character patterns from a dataset of names and generates new name-like sequences based on a given starting character.

The project demonstrates the fundamentals of language model training, including character tokenization, vocabulary creation, next-character prediction, training and validation loss, and text generation.

## Objectives
- Prepare and clean a text dataset.
- Build a character-level vocabulary.
- Implement text encoding and decoding.
- Split the dataset into training and validation sets.
- Train a Bigram Language Model using PyTorch.
- Record and visualize training and validation losses.
- Generate names using a starting character.
- Compare generated outputs before and after training.

## Dataset
- **Dataset:** Popular Names by Country
- **Source:** [GitHub Dataset Repository](https://github.com/sigpwned/popular-names-by-country-dataset)
- **Selected column:** Romanized Name
- **Original dataset size:** 2,480 rows
- **Unique names used:** 1,394

The dataset was cleaned by removing missing values, empty entries, and duplicate names.

## Technologies Used
- Python
- PyTorch
- Pandas
- Matplotlib
- Google Colab

## Model Architecture
A Bigram Language Model was implemented using PyTorch's `nn.Embedding` layer.

The model predicts the next character based only on the current character.

**Workflow:**

1. Dataset preparation
2. Character-level tokenization
3. Vocabulary creation
4. Encoding and decoding
5. Training and validation split (80:20)
6. Bigram model creation
7. Model training using Adam optimizer
8. Loss calculation using Cross-Entropy Loss
9. Character generation using Softmax and sampling

## Training Configuration
- Training steps: 1,000
- Optimizer: Adam
- Learning rate: 0.01
- Loss function: Cross-Entropy Loss
- Training samples: 80%
- Validation samples: 20%

## Training Results

| Metric | Initial Loss | Final Loss |
|---|---:|---:|
| Training Loss | 5.1488 | 2.4192 |
| Validation Loss | 5.1211 | 2.7135 |

Both training and validation losses decreased, indicating that the model learned character-level patterns from the dataset.

## Before and After Training

**Before Training:** The randomly initialized model generated meaningless character sequences.

**After Training:** The trained model generated more name-like character sequences by learning patterns from the dataset.

## Sample Generated Names

The model generated name-like outputs such as:
- Aitanean
- Aj
- An
- Aliaran
- Alsha

Ten generated samples are provided in `generated_names.txt`.

## Project Files

| File | Description |
|---|---|
| `Week2_Character_Level_Language_Model.ipynb` | Complete training notebook |
| `bigram_name_model_1394.pth` | Saved trained PyTorch model |
| `training_validation_losses.csv` | Training and validation loss records |
| `generated_names.txt` | Ten generated name samples |

## How to Run

1. Open the notebook using Google Colab.
2. Install or import the required libraries.
3. Run the notebook cells in sequence.
4. Load the dataset.
5. Train the Bigram Language Model.
6. Generate names using a starting character.

## Learning Outcomes

Through this project, I learned:
- Character-level tokenization and vocabulary creation.
- How language models predict the next token.
- How Bigram Language Models work.
- Training, validation, and loss evaluation.
- Backpropagation and optimization using PyTorch.
- Sampling and temperature-based text generation.
- Saving and loading trained models.

## Conclusion

This project provided practical experience in building and training a small language model from scratch using PyTorch. It helped develop an understanding of the fundamental concepts behind language modeling and text generation.

---

**Project:** Week 2 – Assignment 2 and Mini Project 2  
**Topic:** Creating a Character-Level Text Generator  
**Framework:** PyTorch![Uploading image.png…]()
