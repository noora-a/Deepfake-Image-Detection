# Deepfake Image Detection

Classifying images as real or fake with a custom CNN, MobileNetV2 and VGG19. Built for the Programming for Data Analytics II course.

## Results

Test set of 733 images, from the saved notebook run.

| Model | Accuracy | ROC AUC | Loss |
|---|---|---|---|
| Custom CNN | 87.86% | 0.9650 | 0.2288 |
| MobileNetV2 (frozen base) | 88.27% | 0.9663 | 0.2329 |
| VGG19 (last 5 layers unfrozen) | 89.77% | 0.9707 | 0.2145 |

VGG19 came out on top, but all three models were close.

## Data

Two Kaggle datasets (no longer available) are merged (3,283 real and 2,441 fake images). Real images are undersampled to give 2,441 per class, then split 70/15/15 into 3,417 training, 732 validation and 733 test images. See [data/README.md](data/README.md).

## How to run

1. Add a real/fake image dataset to Google Drive as described in [data/README.md](data/README.md).
2. Open `DFID_Project_Final_2025_Clean.ipynb` in Google Colab and choose a GPU runtime.
3. Run the cells in order and allow access to Drive when asked.

Running the whole notebook retrains all three models. Results may differ slightly from the table above.

The notebook also includes Grad-CAM visualisations and a Gradio demo for each model. Demo links are temporary.

To install the same package versions, run `pip install -r requirements.txt`. See [models/README.md](models/README.md) for the checkpoints.

## Limitations

- The models were only tested on images from the same merged dataset, so performance on other deepfake sources is unknown.
- All inputs are scaled to 0–1. The pretrained models don't use their own `preprocess_input` functions, which may limit their results.
