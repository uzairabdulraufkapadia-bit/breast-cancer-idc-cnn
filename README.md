# Breast Cancer (IDC) Detection from Histology Images using a CNN

A deep learning project that looks at small microscope images of breast tissue and predicts whether they show **Invasive Ductal Carcinoma (IDC)**, the most common type of breast cancer.

**Course:** Medical Imaging, 8th semester (Fall 2023), BS Biomedical Engineering, Salim Habib University, Karachi
**Team:** Muhammad Uzair Rauf, Savaira Noman, Amna Feroze, Iqra Hanif

## Result

| Metric (test set, 340 images) | Value |
| --- | --- |
| Accuracy | **80.0%** (272 of 340 correct) |
| Precision / Recall / F1 (average) | 0.80 / 0.80 / 0.80 |

![Confusion matrix](images/confusion_matrix.png)

## Data

- Source: Kaggle **Breast Histopathology Images** (50×50 px RGB patches, labelled 0 = no IDC, 1 = IDC):
  https://www.kaggle.com/datasets/paultimothymooney/breast-histopathology-images
- The full dataset has about 278,000 patches from 162 patients. Because of Google Colab memory limits, this project used a **subset of 9,771 patches**.
- The subset was unbalanced (8,044 no-IDC vs 1,727 IDC), so we **balanced it to 3,400 patches (1,700 per class)**.
- The dataset is not included in this repository. Download it from Kaggle.

![Balanced classes](images/balanced_classes.png)
![Sample patches](images/sample_patches.png)

## Method

1. Load the image patches and labels from Google Drive.
2. Balance the two classes (1,700 each).
3. Resize to 256×256 and normalise pixel values to 0–1.
4. Split: 70% train (2,380), 20% validation (680), 10% test (340).
5. Train a CNN (TensorFlow/Keras): 4 convolution blocks (32 → 64 → 128 → 130 filters) with batch normalisation and max-pooling, dropout 0.5 and a softmax output (~282k parameters).
6. Adam optimiser (learning rate 0.001), early stopping and learning-rate reduction on plateau.
7. Evaluate with accuracy, confusion matrix and classification report.

![Accuracy](images/accuracy_curve.png)
![Loss](images/loss_curve.png)

## Limitations

- Trained on a small part of the dataset (3,400 of ~278,000 patches), so results may change on the full data.
- The gap between training and validation loss shows some overfitting.
- Next steps: train on more data, add data augmentation, and try transfer learning (for example ResNet or EfficientNet).

## How to run

1. Open `IDC_Breast_Cancer_CNN.ipynb` in Google Colab.
2. Download the Kaggle dataset and put the patient folders in your Google Drive (the notebook reads `My Drive/ImageData`).
3. Run the cells from top to bottom. Packages: see `requirements.txt`.

## Files

| File | What it is |
| --- | --- |
| `IDC_Breast_Cancer_CNN.ipynb` | Full notebook with outputs |
| `images/` | Result charts from the notebook |
| `requirements.txt` | Python packages used |
