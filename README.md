# Happy or Sad Image Classifier

## Project Description

This project uses a machine learning model created with Google Teachable Machine.

The model classifies an image into one of two classes:

- Happy
- Sad

The trained model was exported in TensorFlow Keras format and tested using Python.

## Project Files

- `Happy_or_Sad.ipynb` – Python code used to load and test the model.
- `keras_model.h5` – The trained image classification model.
- `labels.txt` – The names of the model classes.
- `test_image.jpeg` – The image used to test the model.
- `Output.png` – Screenshot of the prediction result.

## How the Project Works

1. The model is loaded using Keras.
2. The test image is opened and resized to `224 × 224`.
3. The image values are normalized.
4. The model predicts whether the image is Happy or Sad.
5. The predicted class and confidence score are displayed.

## Example Result

```text
Class: 0 Happy
Confidence: 0.9789219
```

The model predicted that the person in the test image was **Happy** with approximately **97.89% confidence**.

## Tools Used

- Google Teachable Machine
- Python
- TensorFlow / Keras
- NumPy
- Pillow
- Google Colab
