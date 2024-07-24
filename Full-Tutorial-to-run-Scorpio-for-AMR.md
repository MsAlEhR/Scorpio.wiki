# Running Scorpio for AMR Analysis with Singularity

## Overview

This guide will walk you through setting up and running the entire pipeline using Singularity for AMR analysis. The Scorpio-BigDynamic model, initially trained for gene-taxa dataset, will be used on an AMR dataset, combining CARD+ MEGARes.

### Step-by-Step Instructions

1. **Clone Repository**: `git clone https://github.com/MsAlEhR/Scorpio.git`
2. **Pull Singularity Image**: `singularity pull docker://eesilab/scorpio`
3. **Create Database**: Run `createdb` script to create FAISS index for AMR and configure all confidence-score models for inference.
4. **Run Inferences**: Run `inference` script on test file.



```python

```


```python

```

# Setting Up the Environment

Before you begin, ensure you have `git` and `git-lfs` installed on your system to clone the repository. Git LFS (Large File Storage) is necessary to handle files larger than 100MB. You can install `git-lfs` by following the instructions on the [Git LFS website](https://git-lfs.github.com/). Alternatively, you can download the ZIP file from GitHub without needing to have `git` and `git-lfs` installed.



```python
# Install Git LFS
! git lfs install
```

    Updated Git hooks.
    Git LFS initialized.


Next, clone the Scorpio repository from GitHub to your local machine. This repository contains all the necessary files and scripts to run the pipeline.


```python
# Clone the Scorpio repository
! git clone https://github.com/MsAlEhR/Scorpio.git
```

    Cloning into 'Scorpio'...
    remote: Enumerating objects: 208, done.[K
    remote: Counting objects: 100% (48/48), done.[K
    remote: Compressing objects: 100% (30/30), done.[K
    remote: Total 208 (delta 26), reused 22 (delta 12), pack-reused 160[K
    Receiving objects: 100% (208/208), 70.52 MiB | 69.91 MiB/s, done.
    Resolving deltas: 100% (95/95), done.


### To set up the environment, pull the Singularity image from Docker.


```python
! singularity pull docker://eesilab/scorpio
```

# Create Database with Singularity

The following command mounts the current working directory to the `/workspace` directory inside the container, then runs the `createdb` script with the specified arguments. Two important parameters are `--output` and providing the training, validation, and metadata files. In this example, `--output` is set to `/workspace/db_AMR`, which will include index files and confidence score models, and `--val_fasta` is defined to train the confidence score model.



```python

! singularity run --bind ${PWD}:/workspace scorpio_latest.sif createdb \
    --scorpio_model "/workspace/Scorpio/models/Scorpio-BigDynamic" \
    --db_fasta "/workspace/Scorpio/data/data-amr/train.fasta" \
    --val_fasta "/workspace/Scorpio/data/data-amr/val.fasta" \
    --metadata "/workspace/Scorpio/data/data-amr/metadata.csv" \
    --cal_kmer_freq False \
    --output "/workspace/db_AMR" \
    --max_len 2096 \
    --num_distance 2000 \
    --batch_size 100

```

    Loading data ....
    100%|█████████████████████████████████████| 2961/2961 [00:01<00:00, 1750.36it/s]
    100%|███████████████████████████████████████| 206/206 [00:00<00:00, 1695.05it/s]
    Loading Model ....
    Generating embeddings ....
      0%|                                                     | 0/3 [00:00<?, ?it/s]Input ids are automatically padded from 2096 to 2112 to be a multiple of `config.block_size`: 64
    100%|█████████████████████████████████████████████| 3/3 [00:48<00:00, 16.22s/it]
    (206, 256) lenght of embeddings
    100%|███████████████████████████████████████████| 30/30 [10:12<00:00, 20.42s/it]
    Creating index ....
    Indexing Done.
    Faiss Searching (Number of hits=46) ....
    ['h0-Gene Family', 'h0-Resistance Mechanism', 'h0-Drug Class']
    100%|██████████████████████████████████████| 2000/2000 [00:08<00:00, 236.86it/s]
    100%|██████████████████████████████████████| 2000/2000 [00:03<00:00, 507.99it/s]
    100%|██████████████████████████████████████| 2000/2000 [00:03<00:00, 506.93it/s]



```python
! ls -lvh db_AMR/
```

    total 4.7M
    -rw-rw-r-- 1 sr3622 rosenMRIGrp  20K Jul 24 10:47 'confidence_h0-Drug Class.pth'
    -rw-rw-r-- 1 sr3622 rosenMRIGrp  20K Jul 24 10:47 'confidence_h0-Gene Family.pth'
    -rw-rw-r-- 1 sr3622 rosenMRIGrp  20K Jul 24 10:47 'confidence_h0-Resistance Mechanism.pth'
    -rw-rw-r-- 1 sr3622 rosenMRIGrp 1.5M Jul 24 10:46  db_embeddings.npy
    -rw-rw-r-- 1 sr3622 rosenMRIGrp 1.5M Jul 24 10:46  faiss_index
    -rw-rw-r-- 1 sr3622 rosenMRIGrp  350 Jul 24 10:46  params.yaml
    -rw-rw-r-- 1 sr3622 rosenMRIGrp  24K Jul 24 10:46  train_indices.npy
    -rw-rw-r-- 1 sr3622 rosenMRIGrp 104K Jul 24 10:46  val_embeddings.npy


### Explanation of Files

- **confidence_h0-Drug Class.pth**: PyTorch model file for confidence scores related to drug class predictions.
- **confidence_h0-Gene Family.pth**: PyTorch model file for confidence scores related to gene family predictions.
- **confidence_h0-Resistance Mechanism.pth**: PyTorch model file for confidence scores related to resistance mechanism predictions.
- **db_embeddings.npy**: Numpy file containing the database embeddings.
- **faiss_index**: FAISS index file used for fast similarity search during inference.
- **params.yaml**: YAML file containing the parameters and configurations for the model.
- **train_indices.npy**: Numpy file containing the database indices.
- **val_embeddings.npy**: Numpy file containing the embeddings of the validation data.

# Running Inference with Singularity

The following command runs the inference step using Singularity. It mounts the current working directory to the `/workspace` directory inside the container and executes the `inference` script with the specified arguments.



```python

! singularity run --bind ${PWD}:/workspace scorpio_latest.sif inference \
    --db_path "/workspace/db_AMR" \
    --number_hit 10 \
    --test_fasta "/workspace/Scorpio/data/data-amr/test.fasta" \
    --output "/workspace/Output_result" 


```

    Index File Loaded
    Loading data ....
    100%|███████████████████████████████████████| 806/806 [00:00<00:00, 1837.04it/s]
    Loading Model ....
    Generating embeddings ....
      0%|                                                     | 0/9 [00:00<?, ?it/s]Input ids are automatically padded from 2096 to 2112 to be a multiple of `config.block_size`: 64
    100%|█████████████████████████████████████████████| 9/9 [02:50<00:00, 18.98s/it]
    Faiss Searching (Number of hits=10) ....
    Model for level h0-Resistance Mechanism loaded successfully.
    Model for level h0-Drug Class loaded successfully.
    Model for level h0-Gene Family loaded successfully.
    100%|█████████████████████████████████████████████| 3/3 [00:00<00:00, 14.68it/s]
    100%|█████████████████████████████████████████████| 3/3 [00:00<00:00,  3.87it/s]
    /opt/conda/envs/scorpio/bin/inference.py:241: DeprecationWarning: DataFrameGroupBy.apply operated on the grouping columns. This behavior is deprecated, and in a future version of pandas the grouping columns will be excluded from the operation. Either pass `include_groups=False` to exclude the groupings or explicitly select the grouping columns after groupby to silence this warning.
      probabilities = grouped.apply(calculate_confidence, levels=hierarchy).reset_index()



```python
!ls -lvh Output_result
```

    total 2.3M
    -rw-rw-r-- 1 sr3622 rosenMRIGrp 437K Jul 24 12:32 Output.tsv
    -rw-rw-r-- 1 sr3622 rosenMRIGrp 177K Jul 24 12:32 Prediction.tsv
    -rw-rw-r-- 1 sr3622 rosenMRIGrp 807K Jul 24 12:32 test_embeddings.npy



```python

```

# Results 


```python

```

## Explanation of Output Columns

The table below defines each column for each hit of a query, based on the number of hits specified. For example, if the number of hits is set to 10, there will be 10 rows for each query.



| Column                          | Description                                                                                     |
|---------------------------------|-------------------------------------------------------------------------------------------------|
| 0                               | Query index                                                                                     |
| 1                               | Target index                                                                                    |
| 2                               | FAISS distance value of query to target                                                         |
| h0-Resistance Mechanism_dist    | Confidence score derived from distance (CONF_DIST) for Resistance Mechanism                     |
| h0-Drug Class_dist              | Confidence score derived from distance (CONF_DIST) for Drug Class                               |
| h0-Gene Family_dist             | Confidence score derived from distance (CONF_DIST) for Gene Family                              |



```python
import pandas as pd

output = pd.read_csv("Output_result/Output.tsv",sep="\t")
output.head(5)

```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Unnamed: 0</th>
      <th>0</th>
      <th>1</th>
      <th>2</th>
      <th>h0-Resistance Mechanism_dist</th>
      <th>h0-Drug Class_dist</th>
      <th>h0-Gene Family_dist</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>2961</td>
      <td>640</td>
      <td>0.016827</td>
      <td>1.006068</td>
      <td>1.006281</td>
      <td>0.957758</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>2961</td>
      <td>1882</td>
      <td>0.031147</td>
      <td>1.005906</td>
      <td>1.006114</td>
      <td>0.958403</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>2961</td>
      <td>2461</td>
      <td>0.345009</td>
      <td>1.003704</td>
      <td>1.003579</td>
      <td>0.963242</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>2961</td>
      <td>1344</td>
      <td>1.171066</td>
      <td>0.999642</td>
      <td>0.999819</td>
      <td>0.980433</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>2961</td>
      <td>2378</td>
      <td>1.195591</td>
      <td>0.999001</td>
      <td>0.999249</td>
      <td>0.980646</td>
    </tr>
  </tbody>
</table>
</div>



## Explanation of Results Columns

This table provides a clear definition for each column in the `results.tsv` file, focusing on query indices and the confidence scores for various predictions.

| Column            | Description                                                   |
|-------------------|---------------------------------------------------------------|
| 0                 | Query index                                                   |
| h*_query          | Correct label for Level *                                     |
| h*_predicted      | Predicted label for Level *                                   |
| h*_probability    | Confidence score of the prediction for Level *                |




```python
Result = pd.read_csv("Output_result/Prediction.tsv",sep="\t")
Result.head(5)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Unnamed: 0</th>
      <th>0</th>
      <th>h0-Gene Family_query</th>
      <th>h0-Gene Family_predicted</th>
      <th>h0-Gene Family_probability</th>
      <th>h0-Gene Family_dist</th>
      <th>h0-Resistance Mechanism_query</th>
      <th>h0-Resistance Mechanism_predicted</th>
      <th>h0-Resistance Mechanism_probability</th>
      <th>h0-Resistance Mechanism_dist</th>
      <th>h0-Drug Class_query</th>
      <th>h0-Drug Class_predicted</th>
      <th>h0-Drug Class_probability</th>
      <th>h0-Drug Class_dist</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>2961</td>
      <td>gene(s) or protein(s) associated with a glycop...</td>
      <td>gene(s) or protein(s) associated with a glycop...</td>
      <td>0.588387</td>
      <td>0.681065</td>
      <td>antibiotic target alteration</td>
      <td>antibiotic target alteration</td>
      <td>0.603641</td>
      <td>0.681065</td>
      <td>Glycopeptides</td>
      <td>Glycopeptides</td>
      <td>0.603769</td>
      <td>7.314049</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>2962</td>
      <td>beta-lactamase</td>
      <td>beta-lactamase</td>
      <td>0.928754</td>
      <td>6.547243</td>
      <td>antibiotic inactivation</td>
      <td>antibiotic inactivation</td>
      <td>0.993809</td>
      <td>6.547243</td>
      <td>betalactams</td>
      <td>betalactams</td>
      <td>0.790331</td>
      <td>6.663003</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>2963</td>
      <td>beta-lactamase</td>
      <td>beta-lactamase</td>
      <td>0.968748</td>
      <td>0.470511</td>
      <td>antibiotic inactivation</td>
      <td>antibiotic inactivation</td>
      <td>1.002395</td>
      <td>0.470511</td>
      <td>betalactams</td>
      <td>betalactams</td>
      <td>1.002305</td>
      <td>0.470511</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>2964</td>
      <td>beta-lactamase</td>
      <td>beta-lactamase</td>
      <td>0.969961</td>
      <td>1.897729</td>
      <td>antibiotic inactivation</td>
      <td>antibiotic inactivation</td>
      <td>1.010287</td>
      <td>1.897729</td>
      <td>betalactams</td>
      <td>betalactams</td>
      <td>1.011325</td>
      <td>1.897729</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>2965</td>
      <td>beta-lactamase</td>
      <td>beta-lactamase</td>
      <td>0.962317</td>
      <td>0.027799</td>
      <td>antibiotic inactivation</td>
      <td>antibiotic inactivation</td>
      <td>1.006245</td>
      <td>0.027799</td>
      <td>betalactams</td>
      <td>betalactams</td>
      <td>1.006464</td>
      <td>0.027799</td>
    </tr>
  </tbody>
</table>
</div>




```python

```


```python
import pandas as pd

# Load the results file
results = pd.read_csv("Output_result/Prediction.tsv", sep="\t")

# Extract unique levels from the columns
levels = set(col.split('_')[0] for col in results.columns if 'query' in col)

# Initialize a dictionary to store accuracies
accuracies = {}

# Calculate accuracy for each level
for level in levels:
    query_col = f'{level}_query'
    predicted_col = f'{level}_predicted'
    
    # Check if both columns exist in the DataFrame
    if query_col in results.columns and predicted_col in results.columns:
        correct_predictions = results[results[query_col] == results[predicted_col]]
        accuracy = len(correct_predictions) / len(results)
        accuracies[level] = accuracy

# Print accuracies
print("This is the result of 10 hits")
for level, accuracy in accuracies.items():
    print(f'Accuracy for {level}: {accuracy:.2f}')

```

    This is the result of 10 hits
    Accuracy for h0-Resistance Mechanism: 0.96
    Accuracy for h0-Drug Class: 0.94
    Accuracy for h0-Gene Family: 0.91



```python

```


```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load the results file
results = pd.read_csv("Output_result/Prediction.tsv", sep="\t")

# Extract unique levels from the columns
levels = sorted(set(col.split('_')[0] for col in results.columns if 'query' in col))

# Determine the number of columns for subplots
num_levels = len(levels)
fig, axes = plt.subplots(1, num_levels, figsize=(4 * num_levels, 4), sharey=True)

# Plot the distribution of probabilities for each level side by side
for i, level in enumerate(levels):
    query_col = f'{level}_query'
    predicted_col = f'{level}_predicted'
    prob_col = f'{level}_probability'
    
    # Check if all necessary columns exist in the DataFrame
    if query_col in results.columns and predicted_col in results.columns and prob_col in results.columns:
        results['is_correct'] = results[query_col] == results[predicted_col]
        
        sns.kdeplot(data=results, x=prob_col, hue='is_correct', fill=True, common_norm=False, palette={True: 'green', False: 'red'}, ax=axes[i])
        axes[i].set_title(f'Confidence Score-{level}')
        axes[i].set_xlabel('Confidence Score')
        axes[i].set_ylabel('Density')
        axes[i].legend(title='Correct Prediction', labels=['Yes', 'No'])

plt.tight_layout()
plt.show()

```


    
![png](output_26_0.png)
    



```python

```
