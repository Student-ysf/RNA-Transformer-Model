# RNA-Transformer-StrAlign

## Overview
**RNA-Transformer-StrAlign** is a deep learning model based on the Transformer architecture, designed specifically for RNA sequence alignment while considering secondary structure.  
It leverages self-attention mechanisms to capture long-range dependencies between nucleotides, enabling accurate alignment of RNA sequences, especially for structured regions like stems, loops, and bulges.

---

## Features
- Align RNA sequences with consideration of secondary structure.
- Capture long-range dependencies between nucleotides.
- Generate similarity matrices and alignment scores.
- Compatible with multiple RNA types (mRNA, tRNA, lncRNA, etc.).
- Pre-trained model available: `best_transformer_rnastralign.pt`.

---

## Installation
Clone the repository and install the dependencies:

```bash
git clone https://github.com/Student-ysf/RNA-Transformer-Model-.git
cd RNA-Transformer-Model
pip install -r requirements.txt






 Dependencies include:

Python >= 3.8

PyTorch

NumPy

pandas

scikit-learn

optionally: CUDA for GPU acceleration


Usage
Load Pre-trained Model
import torch
from rna_transformer_model import RNA_Transformer

# Initialize model
model = RNA_Transformer(
    input_dim=4,      # Nucleotides A,U,C,G
    model_dim=512,
    num_heads=8,
    num_layers=6
)

# Load the pre-trained weights
model.load_state_dict(torch.load("best_transformer_rnastralign.pt", map_location='cpu'))
model.eval()


HOW IT WORKS


Input: RNA sequences, optional secondary structure information.

Embedding: Each nucleotide is converted into a vector embedding. Structural features can be included.

Transformer Encoder: Captures long-range dependencies using self-attention layers.

Similarity Matrix: Calculates pairwise similarity between nucleotides of the sequences.

Alignment Prediction: Generates the best RNA alignment using the similarity matrix.

Output: Aligned RNA sequences and alignment scores.





RNA Sequence 1 ----\
                     \
RNA Sequence 2 ------> [Embedding + Positional Encoding] ---> [Transformer Encoder Layers]
                                                          \
                                                           --> [Similarity Matrix] ---> [Alignment Prediction]
                                                          /
Additional Structural Info -----------------------------/







Dataset

Input sequences can be in FASTA format or numerically encoded:

A → 0

U → 1

C → 2

G → 3

Optional: Include structural features per nucleotide.






@article{rna_transformer2025,
  title={RNA-Transformer-StrAlign: Deep Learning for RNA Sequence Alignment with Secondary Structure},
  author={Anonymous},
  journal={bioRxiv},
  year={2025}
}







Contributing

Contributions are welcome! Open issues or pull requests for:

Improving RNA alignment accuracy

Supporting additional RNA types

Adding visualization tools for alignments
