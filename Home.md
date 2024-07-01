
# Scorpio Triplet Trainer User Guide

## Introduction

The Scorpio Triplet Trainer is a tool for training triplet networks using contrastive learning on any data with hierarchical information. This guide provides instructions on how to use the `triplet_trainer.py` script, including the necessary arguments and example usage.

## Installation

Ensure you have the required dependencies installed. You can install them using:

```bash
pip install -r requirements.txt
```

## Input Structure

The input directory should have the following structure:

```
.
├── hierarchical-level.txt
├── test.fasta
├── train.fasta
├── val.fasta
```

### Additional File for Training from Embeddings

When training from pre-computed embeddings, the following file is also required:

```
.
├── embeddings.npy
```

### File Descriptions

- `hierarchical-level.txt`: Contains the hierarchical level information.
- `test.fasta`: FASTA file for test data.
- `train.fasta`: FASTA file for training data.
- `val.fasta`: FASTA file for validation data.
- `embeddings.npy`: Contains the pre-computed embeddings (only required when training from embeddings).

All files must be named exactly as specified above.

## Script Usage

### Arguments

The script accepts the following arguments:

- `--output` (str): Output Directory
- `--input` (str): Input Directory
- `--exp_name` (str): Experiment Name (default: "Triplet_results")
- `--learning_rate` (float): Learning Rate (default: 0.0001)
- `--batch_size` (int): Batch Size (default: 32)
- `--num_epochs` (int): Number of Epochs (default: 150)
- `--n_classes` (int): Number of Levels (default: 5)
- `--pre_trained_model` (str): Path to your LLM model or Huggingface model (default: "")
- `--embedding_size` (int): Size of the embedding vectors (default: 4096)
- `--from_embedding` (bool): Use Pre-computed embedding (True/False)

### Example Commands

#### Running with Pre-trained Model

To run the triplet trainer using a pre-trained model, use the following command:

```bash
%time
!python triplet_trainer.py \
    --output "./output" \
    --input "./input" \
    --learning_rate 0.0001 \
    --batch_size 4 \
    --num_epochs 2 \
    --n_classes 4 \
    --pre_trained_model "MsAlEhR/MetaBERTa-bigbird-gene" \
    --embedding_size 1024 \
    --from_embedding False
```

#### Running from Embedding

To run the triplet trainer using embeddings directly without a pre-trained model, use the following command:

```bash
%time
!python triplet_trainer.py \
    --output "./output" \
    --input "./input" \
    --learning_rate 0.0001 \
    --batch_size 4 \
    --num_epochs 2 \
    --n_classes 4 \
    --pre_trained_model "" \
    --embedding_size 4096 \
    --from_embedding True
```

