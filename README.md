# AI Image Classifier 🖼️

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-orange)](https://streamlit.io/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-blueviolet)](https://www.tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**AI Image Classifier** is a web application that uses **MobileNetV2** from TensorFlow to classify images into categories based on ImageNet classes. Users can upload images, and the app predicts the top 3 most likely classes with probabilities.

---

## Features
- **Image Upload**: Accepts JPG, JPEG, and PNG formats.
- **Pretrained MobileNetV2**: Provides high-accuracy predictions on a wide range of images.
- **Top-3 Predictions**: Displays the three most likely classes with probabilities.
- **Interactive Web Interface**: Built with Streamlit for simple, user-friendly usage.
- **Cached Model Loading**: Ensures faster performance on repeated use.

---

## Getting Started

### Prerequisites
- Python 3.10+
- Streamlit
- TensorFlow
- OpenCV
- PIL (Pillow)
- NumPy

### Installation
1. Clone the repository:
```bash
git clone https://github.com/your-username/ai-image-classifier.git
cd ai-image-classifier
````

2. Install dependencies:

```bash
pip install -r requirements.txt
```

### Running the App

```bash
streamlit run app.py
```

* Upload your image (JPG, JPEG, PNG).
* Click **Classify Image** to get predictions.
* View the top 3 predicted classes with their probabilities.

---

## Example Use

1. Upload an image of a dog.
2. Click **Classify Image**.
3. See results like:

```
**Labrador_retriever**: 95.12%
**golden_retriever**: 3.45%
**beagle**: 1.43%
```

---

## Extending the App

* Use a different pretrained model (e.g., ResNet50, EfficientNet).
* Show more than top-3 predictions.
* Add image preprocessing options (e.g., normalization, augmentation).
* Integrate with a web API or mobile frontend.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

