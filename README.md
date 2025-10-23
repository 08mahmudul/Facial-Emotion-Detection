# 😊 Facial Emotion Detection using CNN, VGG16 & EfficientNetB0

A deep learning project by **Mahmudul Hasan** 👨‍💻  
Built a **Facial Emotion Detection System** that classifies human emotions such as **Happy, Sad, Angry, Surprise, Neutral, Fear, Disgust** using the **FER2013 dataset**.

---

## 🧠 Project Overview
The goal of this project is to enable machines to recognize human emotions from facial expressions using **Convolutional Neural Networks (CNN)** and **Transfer Learning**.

Three different architectures were implemented and compared:
1. Custom **CNN Model**
2. **VGG16** (pretrained on ImageNet)
3. **EfficientNetB0** (with fine-tuning and data augmentation)

---

## 📊 Dataset
- **Dataset Name:** FER2013 (Facial Expression Recognition 2013)  
- **Source:** Kaggle  
- **Classes:** Angry, Disgust, Fear, Happy, Sad, Surprise, Neutral  
- **Total Images:** ~35,000 (48x48 grayscale faces)

---

## ⚙️ Model Architectures

### 🔹 CNN Model
- 3 Convolutional layers (ReLU + MaxPooling)
- Flatten → Dense(128) → Dropout(0.5) → Output(Softmax)
- Accuracy: **~74%**

### 🔹 VGG16 (Transfer Learning)
- Base model: VGG16 (ImageNet weights)
- Custom dense layers for emotion classification
- Accuracy: **~81%**

### 🔹 EfficientNetB0 (Fine-tuned)
- Used **EfficientNetB0** pretrained on ImageNet
- Added **GlobalAveragePooling2D**, **Dense**, and **Dropout layers**
- Applied **data augmentation** and **early stopping**
- Final accuracy: **85%+**

---

## 📈 Results & Visualizations
| Model | Accuracy | Loss |
|--------|-----------|------|
| CNN | 74% | 0.67 |
| VGG16 | 81% | 0.43 |
| EfficientNetB0 | **85%+** | **0.38** |

---


---

## 🧩 Technologies Used
- **Python**
- **TensorFlow / Keras**
- **NumPy, Pandas, Matplotlib, Seaborn**
- **VGG16, EfficientNetB0 (Transfer Learning)**

---

## 🚀 Key Achievements
✅ Achieved **85%+ accuracy** using **EfficientNetB0**  
✅ Implemented **data augmentation** for generalization  
✅ Applied **transfer learning and fine-tuning**  
✅ Compared 3 architectures (CNN, VGG16, EfficientNetB0)

---

## 🧪 Future Improvements
- Integrate **real-time emotion detection** using OpenCV  
- Deploy using **Flask or Streamlit**  
- Train with larger datasets for multi-race expression coverage  

---

## 👨‍💻 Author
**Mahmudul Hasan**  
Deep Learning & Computer Vision Enthusiast  
📧 [hasanphotography08@gmail.com](mailto:hasanphotography08@gmail.com)

---

## 🏷️ Tags
#DeepLearning #CNN #VGG16 #EfficientNetB0 #FacialEmotionDetection #TensorFlow #Keras #ComputerVision #MahmudulHasan
