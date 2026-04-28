# Plant Disease Detection Project

## Description

This project detects plant type (Pepper, Potato, Tomato) and identifies diseases from leaf images using machine learning.

---

## Dataset

This project uses the PlantVillage dataset.

👉 Download it from:
https://www.kaggle.com/datasets/emmarex/plantdisease

Place the dataset in:

```
C:\Users\YourName\Downloads\PlantVillage\PlantVillage
```

---

## Requirements

Install dependencies:

```
pip install opencv-python numpy scikit-learn matplotlib scikit-image joblib
```

---

## How to Run

### 1. Train the model

Run the training part of the notebook/script to generate `.pkl` files.

### 2. Test prediction

Change the image path:

```
test_path = "your_image.jpg"
```

Then run the prediction section.

---


## Notes

* `.pkl` files are not included — they are generated after training.
* Dataset is not included due to size.

---


