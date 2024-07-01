# Scorpio CreateDb User Guide

## Introduction

The `createdb` script is used to create a database for the Scorpio model. This guide provides instructions on how to use the `createdb.py` script, including the necessary arguments and example usage.



## Script Usage

### Arguments

The script accepts the following arguments:

- `--scorpio_model` (str): Path to the Scorpio model
- `--output` (str): Output DB Folder
- `--db_fasta` (str): Fasta File
- `--val_fasta` (str): Validation Fasta File 
- `--max_len` (int): Maximum Length of Sequence
- `--batch_size` (int): Batch size (default: 60)
- `--db_embedding` (str): Embedding File 
- `--val_embedding` (str): Validation Embedding File 
- `--metadata` (str): Metadata File 
- `--cal_kmer_freq` (bool): Calculate Kmer Frequency (default: False)
- `--num_distance` (int): Number of Distances which is parameter for confidence score training (default: 2000)

### Example Command

To run the `createdb.py` script, use the following command:

```bash

!python createdb.py  --scorpio_model "../SweatTriplet/log/data-full-gene-6mer-freq/100_epoch_numclass_5_gene_256_btchsize_prev_loss_batch_har_False/" \
                     --db_fasta "./data/data-amr/train.fasta" \
                     --val_fasta "./data/data-amr/train.fasta" \
                     --metadata "./data/data-amr/metadata.csv" \
                     --db_embedding "" \
                     --val_embedding "" \
                     --cal_kmer_freq True \
                     --output "new_out" \
                     --max_len 2096 \
                     --num_distance 2000 \
                     --batch_size 100
```


