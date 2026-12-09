# House visibility classification

Can EfficientNet-B3 recognize a visible house when each training photograph is evaluated in a held-out fold?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## House recognition across five folds

**Five-fold OOF accuracy 95.8%** (cell 23). The fold table lists the best validation accuracy recorded within each fold. The overall score uses the pooled held-out predictions.

| Fold | Best validation accuracy |
|---|---:|
| 1 | 0.9695 |
| 2 | 0.9543 |
| 3 | 0.9577 |
| 4 | 0.9593 |
| 5 | 0.9508 |

## How it works

I classified whether a house was visible in each challenge photograph. Training labels are read from train.csv, and the submission template determines the order of test predictions.

EfficientNet-B3 predicts whether a house is visible in each image. For each fold, training uses the remaining images. Combining held-out predictions gives one out-of-fold prediction for every labeled training image.

```mermaid
flowchart TD
    n0["Labeled images"]
    n1["Augmentation"]
    n2["EfficientNet-B3"]
    n3["Five stratified folds"]
    n4["Out-of-fold house predictions"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Challenge brief

Kaggle distributes training photographs in train/, their annotations in train.csv, and the evaluation photographs in test/. The submission template defines the expected rows. Kaggle uses classification accuracy, and the notebook estimates that metric locally across five folds.

Each test image contributes one binary decision to the accuracy score. A false positive and a false negative each cost one correct prediction. The notebook follows the same decision rule in cross-validation, where the reference labels are available for checking individual folds.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-season-6-individual-hackathon-house-recognition) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-season-6-individual-hackathon-house-recognition/data)

## Run the project

Extract the competition images under /content/train/train and load the labels using the paths in the configuration. Run augmentation and the five-fold training loop on a GPU before assembling the predictions.

[Main notebook](notebooks/main.ipynb)

Archived source: `Final_K_Fold_House_recognition_1.ipynb`. Cell numbers refer to the saved notebook order.
