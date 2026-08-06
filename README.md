# nanoGPT
Built a GPT-style autoregressive language model in PyTorch from scratch using the Transformer architecture. Implemented token embeddings, multi-head masked self-attention, positional embeddings, feed-forward networks, residual connections, and text generation through next-token prediction.
# NanoGPT - GPT Style Language Model

A lightweight implementation of a GPT-style Transformer language model built from scratch in PyTorch. The project demonstrates the core concepts behind modern Large Language Models (LLMs), including masked self-attention, transformer blocks, autoregressive text generation, and next-token prediction.

---

## Features

- Built entirely using PyTorch
- Character-level language modeling
- Token & positional embeddings
- Multi-Head Masked Self-Attention
- Feed Forward Neural Networks
- Residual Connections
- Layer Normalization
- Dropout Regularization
- Autoregressive text generation
- GPU support (CUDA if available)

---

## Tech Stack

- Python
- PyTorch
- NumPy
- Matplotlib

---

## Project Structure

```
├── model.py              # GPT model architecture
├── train.py              # Training pipeline
├── generate.py           # Text generation
├── input.txt             # Training dataset
├── config.py             # Hyperparameters
├── requirements.txt
└── README.md
```

---

## Model Architecture

The model consists of:

- Token Embeddings
- Positional Embeddings
- Transformer Blocks
  - Multi-Head Self Attention
  - Feed Forward Network
  - Residual Connections
  - Layer Normalization
- Linear Output Layer
- Softmax for Next Token Prediction

---

## Training

The model is trained using autoregressive language modeling, where it learns to predict the next character in a sequence.

Loss Function:
- Cross Entropy Loss

Optimizer:
- AdamW

Example Hyperparameters:

```
Batch Size: 16
Block Size: 32
Embedding Size: 64
Attention Heads: 4
Transformer Layers: 4
Learning Rate: 1e-3
Max Iterations: 5000
```

---

## Text Generation

After training, the model generates text by repeatedly predicting the probability distribution of the next token and sampling from it.

Example:

```
Input:
"To be"

Output:
"To be, or not to be..."
```

(The generated output depends on the training dataset.)

---

## How to Run

### Clone Repository

```bash
git clone <repository-url>
cd NanoGPT
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Train

```bash
python train.py
```

### Generate Text

```bash
python generate.py
```

---

## Learning Outcomes

Through this project, I gained practical experience with:

- Transformer architecture
- Self-attention mechanism
- Multi-head attention
- Positional encoding
- Language model training
- Token embeddings
- Backpropagation in deep learning
- Text generation using autoregressive decoding

---

## Future Improvements

- Byte Pair Encoding (BPE) tokenizer
- Mixed Precision Training
- Flash Attention
- Model checkpointing
- Larger datasets
- Fine-tuning support
- GPT-2 compatible tokenizer

---

## License

This project is intended for educational and research purposes.
