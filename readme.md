# CIFAR-100 Image Classification using CNN

This project implements a **Convolutional Neural Network (CNN)** using **TensorFlow and Keras** to classify images from the **CIFAR-100 dataset**, which consists of 100 fine-grained object categories.

---

## 📌 Dataset: CIFAR-100
- **Total images:** 60,000  
- **Training images:** 50,000  
- **Testing images:** 10,000  
- **Image size:** 32 × 32 RGB  
- **Classes:** 100  

Each image belongs to one of 100 object categories such as apple, bear, bicycle, dolphin, tiger, etc.

---

## 🧠 Model Architecture
The CNN model is built using the Sequential API:

- Conv2D (64 filters, 3×3, ReLU)
- MaxPooling2D (2×2)
- Conv2D (64 filters, 3×3, ReLU)
- Flatten
- Dense (64 units, ReLU)
- Dense (100 units, Softmax)

This architecture extracts spatial features and performs multi-class classification.

---

## ⚙️ Preprocessing Steps
- Pixel normalization (divide by 255)
- One-hot encoding of labels (100 classes)
- Visualization of sample images using Matplotlib

---

## 🚀 Training Details
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Metrics:** Accuracy  
- **Epochs:** 20  
- **Validation:** Test dataset used for validation

Training and validation accuracy and loss are plotted for performance analysis.

---

## 📊 Evaluation
The trained model is evaluated on the test dataset, and the final test accuracy and loss are displayed.

Additionally, the model:
- Predicts labels on test images
- Displays a test image with its **true label** and **predicted label**

---

## 📦 Requirements
- Python 3.x  
- TensorFlow  
- Keras  
- NumPy  
- Matplotlib  

Install dependencies using:
```
pip install tensorflow keras numpy matplotlib
```

---

## ▶️ How to Run
1. Clone or download the project  
2. Run the Python script containing the model code  
3. Training will start automatically  
4. View accuracy/loss plots and prediction outputs  

---

## 📈 Output
- Training vs Validation Accuracy graph  
- Training vs Validation Loss graph  
- Sample prediction visualization  
- Final test accuracy and loss  

---

## 🧪 Result
This CNN provides a baseline performance for CIFAR-100 classification. Accuracy can be improved further using:
- Deeper CNNs
- Data augmentation
- Dropout & Batch Normalization
- Transfer learning (ResNet, VGG, EfficientNet)

---

## 👨‍💻 Author
Developed as a deep learning practice project using TensorFlow & Keras.
