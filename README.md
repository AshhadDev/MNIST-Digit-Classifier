# 🔢 Handwritten Digit Recognition using CNN

A deep learning project that recognizes handwritten digits using a **Convolutional Neural Network (CNN)** trained on the **MNIST dataset**. The project includes an interactive web interface built with **TensorFlow.js** for real-time digit recognition and a Python training pipeline using TensorFlow/Keras.

> **Demo:** Draw a digit on the canvas or select an MNIST sample to see the model's prediction instantly.

---

## 🚀 Features

* 🧠 CNN-based handwritten digit recognition
* 📚 Trained on the MNIST dataset (60,000 training images)
* 🎨 Interactive drawing canvas
* ⚡ Real-time prediction using TensorFlow.js
* 📈 Live training progress and metrics
* 📊 Accuracy, loss curves, and confusion matrix
* 💾 Model saving and training history export
* 🖼️ Sample digit prediction visualization

---

## 🛠️ Technologies

* Python
* TensorFlow / Keras
* TensorFlow.js
* HTML5
* CSS3
* JavaScript
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📁 Project Structure

```text
Digit-Recognition/
│
├── index.html
├── model_training.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── outputs/
│   ├── best_model.keras
│   ├── digit_model.keras
│   ├── training_history.json
│   ├── training_results.png
│   └── sample_predictions.png
```

---

## 🧠 CNN Architecture

```text
Input (28×28×1)
│
├── Conv2D (32) + BatchNorm + ReLU
├── Conv2D (32) + BatchNorm + ReLU
├── MaxPooling + Dropout
│
├── Conv2D (64) + BatchNorm + ReLU
├── Conv2D (64) + BatchNorm + ReLU
├── MaxPooling + Dropout
│
├── Dense (256) + BatchNorm + Dropout
├── Dense (128) + Dropout
│
└── Softmax Output (10 Classes)
```

---

## 📥 Installation

Clone the repository

```bash
git clone https://github.com/your-username/Digit-Recognition.git
cd Digit-Recognition
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Train the Model

```bash
python model_training.py
```

The script will automatically:

* Download the MNIST dataset
* Train the CNN
* Evaluate on the test set
* Save the trained model
* Save graphs and confusion matrix
* Save training history

---

## 🌐 Run the Web App

Simply open:

```text
index.html
```

in your browser.

No backend is required for the frontend demo.

---

## 📊 Output Files

After training, the following files are generated:

* `digit_model.keras`
* `best_model.keras`
* `training_history.json`
* `training_results.png`
* `sample_predictions.png`

---

## 📈 Expected Performance

| Metric          | Value  |
| --------------- | ------ |
| Test Accuracy   | ~99%   |
| Classes         | 10     |
| Dataset         | MNIST  |
| Training Images | 60,000 |
| Test Images     | 10,000 |

---

## 📌 Future Improvements

* Model export to TensorFlow.js
* Webcam digit recognition
* Custom image upload
* Grad-CAM visualization
* Mobile deployment

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Ashhad Ali**

Artificial Intelligence Engineering Student

Passionate about Artificial Intelligence, Deep Learning, and Computer Vision.

⭐ If you like this project, don't forget to give it a star.
