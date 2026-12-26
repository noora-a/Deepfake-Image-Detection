# Dataset setup

The image datasets aren't included in this repository.

This project used two Kaggle datasets of real and fake images, saved as `deepfake AI-Dataset` and `realvsfake`. They're no longer available, and the original links weren't recorded. Combined, they held 3,283 real and 2,441 fake images.

## Using another dataset

You can use any real/fake image dataset, such as one from Kaggle. Check its licence first. Your results will differ from the ones reported here.

- Arrange it as shown below, or change the four dataset paths in the merge cell. All four folders must exist.
- Give every image a unique filename, because files with the same name overwrite each other when merged.
- Include at least as many real images as fake ones, since the notebook undersamples the real class.
- The notebook loads all images into memory, so start with a few thousand.

## Folder layout

In your Google Drive:

```text
MyDrive/
├── archive/
│   └── deepfake AI-Dataset/
│       ├── real/
│       └── fake/
└── realvsfake/
    └── realvsfake/
        ├── real/
        └── fake/
```

The notebook copies both datasets into `/content/merged_dataset/` on the Colab machine. That folder is temporary and is rebuilt when you run the notebook in a new session.
