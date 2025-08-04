# 📸🧠 CIFAR-10 Object Recognition using ResNet50

This project uses **Transfer Learning with ResNet50** to classify images from the **CIFAR-10 dataset** into 10 categories such as airplane, cat, ship, and truck. It begins with a simple dense neural network and evolves into a powerful image classifier using a pretrained ResNet50 model for enhanced accuracy.

---

## 📂 Dataset

- **Source:** [CIFAR-10 - Kaggle](https://www.kaggle.com/competitions/cifar-10)
- **Total Images Used:** 50,000 (in training set)
- **Training Samples:** 40,000  
- **Testing Samples:** 10,000  
- **Image Dimensions:** 32 × 32 pixels  
- **Channels:** RGB (3 channels)  
- **Labels:** 10 classes (Airplane → 0, Automobile → 1, ..., Truck → 9)

---

## 🚀 Workflow

### 1. **Import Dependencies**
- `NumPy`, `Pandas`, `Matplotlib`, `PIL`, `OpenCV`
- `TensorFlow`, `Keras`, `ResNet50` for deep learning
- `train_test_split` from `sklearn.model_selection`

### 2. **Data Preprocessing**
- Extract dataset using **Kaggle API** and unzip
- Extract `.7z` training data using `py7zr`
- Load images and convert them to NumPy arrays
- Label images using `trainLabels.csv`
- Normalize pixel values to [0, 1] range

### 3. **Model Building**
- Start with a simple neural network using `Dense` layers
- Upgrade to **ResNet50** for transfer learning
  - Load ResNet50 without top layers
  - Add custom layers (BatchNorm, Dense, Dropout)
  - Use **UpSampling2D** to match input size
- Compile with:
  - **Loss:** Sparse Categorical Crossentropy  
  - **Optimizer:** RMSprop (learning rate = 2e-5)  
  - **Metric:** Accuracy

### 4. **Train the Model**
- Train for 10 epochs with validation split (10%)
- Plot training and validation accuracy/loss

### 5. **Evaluate Performance**
- Evaluate model on the test set  
- Display final accuracy and loss  

---

## 📊 Results

- **Training Accuracy:** ~97.76 Improved steadily across epochs  
- **Test Accuracy:**~93.93 Depends on preprocessing and epochs 
- Transfer learning significantly improved performance over a basic model  

---

## 📌 Technologies Used

- Python  
- Google Colab / Jupyter Notebook  
- NumPy, Pandas, Matplotlib  
- TensorFlow / Keras  
- Kaggle API for dataset extraction  
- ResNet50 for transfer learning  

---

## 🔑 Key Learnings

- Applied **Transfer Learning** using ResNet50 for image classification  
- Learned to preprocess and label custom datasets (PNG images + CSV labels)  
- Understood the effect of normalization and upsampling  
- Visualized model performance using training/validation loss and accuracy graphs  
- Integrated Kaggle and 7z extraction in the data pipeline  

---

## 📥 How to Run

1️⃣ **Clone this repository:**

```bash
git clone https://github.com/RONAKBAGRI/CIFAR-10-Object-Recognition-using-ResNet50.git
```

2️⃣ **Install dependencies:**
```bash
pip install numpy pandas matplotlib opencv-python tensorflow py7zr kaggle
```

3️⃣ **Run the notebook:**
```bash
jupyter notebook CIFAR10_Object_Recognition_ResNet50.ipynb
```