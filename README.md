
# 🧠 Brain Tumor Detection Using Deep Learning (CNN)

A Deep Learning-based web application that uses a Convolutional Neural Network (CNN) to classify brain MRI images into four categories:

- 🔴 **Glioma**
- 🟠 **Meningioma**
- 🟡 **Pituitary Tumor**
- 🟢 **No Tumor**

The application provides an interactive Streamlit interface where users can upload MRI scans and receive predicted results along with confidence scores.

## ✨ Key Features

- 📤 Upload brain MRI images in JPG, JPEG, and PNG formats.
- 🧠 Classify MRI images into four categories.
- 📊 Display prediction results with confidence scores.
- 🖼️ Resize images to 224 × 224 pixels and normalize them before prediction.
- ⚡ Generate predictions using a trained deep learning model.
- 💻 Simple and user-friendly Streamlit interface.

## 🛠️ Tech Stack

- 🐍 Python
- 🧠 TensorFlow
- ⚙️ Keras
- 🌐 Streamlit
- 🔢 NumPy
- 🖼️ Pillow
- 🔗 Git & GitHub

## 📂 Project Structure

```text
brain-tumor-detection/
│
├── app.py
├── brain_tumor_cnn.keras
├── requirements.txt
├── runtime.txt
├── README.md
└── brain_tumor_project.ipynb
```

## 🧠 Model Information

The project uses a trained Convolutional Neural Network (CNN) to classify brain MRI images into four categories:

- 🔴 **Glioma:** A type of tumor that develops in the brain or spinal cord.
- 🟠 **Meningioma:** A tumor that develops in the membranes surrounding the brain and spinal cord.
- 🟡 **Pituitary Tumor:** A tumor that develops in the pituitary gland.
- 🟢 **No Tumor:** MRI images classified as having no tumor.

### ⚙️ Image Preprocessing

- Accepts MRI images in JPG, JPEG, and PNG formats.
- Resizes images to **224 × 224 pixels**.
- Normalizes pixel values before prediction.
- Uses the trained CNN model to predict the category and confidence score.

### 📊 Model Performance

- **Evaluation Accuracy:** 71.25%

## 🔮 Future Enhancements

- 📁 Add support for DICOM MRI images.
- 📊 Improve model accuracy and performance.
- 🔍 Add Grad-CAM to highlight important areas in MRI images.
- 🔌 Integrate a FastAPI backend.
- 🐳 Deploy the application using Docker.
- 📱 Improve the interface for mobile users.

## 👩‍💻 Author

**Dhruvisha Vaghela**
