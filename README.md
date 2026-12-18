# Breast Cancer (IDC) Detection from Tissue Images with a CNN

This project uses a small deep learning model to tell if a breast tissue image shows cancer or not. IDC (invasive ductal carcinoma) is the most common type of breast cancer.

## About this project
This was a team project in my Medical Imaging course at Salim Habib University, Karachi (Fall 2023). We also wrote a course research paper about it.

## Why this topic matters to me
It started as a course project. While working with imaging equipment in hospitals, I learned how deeply breast cancer affects a woman's life, and why awareness and finding it early are so important. This is why I want to keep working on AI for breast imaging.

## The data
- Source: public breast tissue images from Kaggle
- Started with 9,771 small images (patches)
- Balanced to 3,400 images: 1,700 with cancer and 1,700 without cancer

## What we did
1. Balanced the data, so the model sees both classes equally.
2. Trained a CNN with 4 blocks in TensorFlow and Keras.
3. Tested it on 340 images.

## Results
| Measure | Result |
|---|---|
| Accuracy | 80.0% (272 of 340) |
| Precision | 0.80 |
| Recall | 0.80 |
| F1 score | 0.80 |

## Limits
- The model is wrong for about 1 in 5 images, so it is not ready for real use.
- It only says cancer or no cancer. It does not show where the cancer is.
- It uses small pieces of tissue images, not full slides or patient scans.
- The dataset is small.

## What I want to learn next
- Segmentation models such as U-Net, which draw the outline of a lesion
- Breast ultrasound images, which are used to check living patients

## Tools
Python, TensorFlow, Keras, Google Colab

## Author
Muhammad Uzair Abdul Rauf Kapadia, Biomedical Engineering graduate, Salim Habib University, Karachi. This was a team project.
