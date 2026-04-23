# Skin Cancer Classification using LeNet & ResNet

## 📌 Project Overview

This project focuses on classifying skin cancer images using deep learning techniques. We implement and compare two convolutional neural network architectures:

* **LeNet** (simple baseline CNN)
* **ResNet** (deeper architecture for improved performance)

The goal is to analyze how model complexity impacts classification accuracy on medical image data.

---

## 📂 Dataset

We use the **HAM10000 ("Human Against Machine with 10000 training images") dataset**:

👉 https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000

This dataset contains dermatoscopic images of different types of skin lesions.

### How to Download

1. Create an account on Kaggle
2. Install Kaggle API:

   ```bash
   pip install kaggle
   ```
3. Set up your Kaggle API key (`kaggle.json`)
4. Download dataset:

   ```bash
   kaggle datasets download -d kmader/skin-cancer-mnist-ham10000
   ```
5. Extract:

   ```bash
   unzip skin-cancer-mnist-ham10000.zip
   ```

---

## ⚙️ Requirements

Install dependencies:

```bash id="k0p2r8"
pip install -r requirements.txt
```

Or manually:

```bash id="zq8p9m"
pip install numpy pandas matplotlib tensorflow keras scikit-learn opencv-python seaborn Pillow tqdm
```

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. Open the notebook:

   ```
   Main_lenet_&_Resnet_DL.ipynb
   ```

3. Update dataset path inside the notebook

4. Run all cells sequentially

---

## 🧠 Models Used

### 🔹 LeNet

* Simple CNN architecture
* Faster training
* Used as a baseline model

### 🔹 ResNet

* Deep residual network
* Handles vanishing gradient problem
* Provides better accuracy on complex datasets

---

## 📊 Results

* Confusion Matrix generated for **LeNet model**
* Confusion Matrix generated for **ResNet model**

These matrices evaluate classification performance by showing correct predictions and misclassifications across different skin lesion classes.

---

## 📁 Project Structure

```id="c1z9qx"
├── Main_lenet_&_Resnet_DL.ipynb
├── README.md
├── requirements.txt
```

---

## 🤝 Contributors

* Venkata Sampath Yelchuri
* Dibya Gyawali
* Bindu Shahi

---

## 📜 License

This project is for educational purposes only.
