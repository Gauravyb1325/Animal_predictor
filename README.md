# Animal Prediction (Cat or Dog)
---

## 🧠 Convolutional Neural Network (CNN) Image Classifier

This project demonstrates how to build and train a **Convolutional Neural Network (CNN)** using **TensorFlow** and **Keras** for image classification.  
The model is trained to classify images into multiple categories using data augmentation and deep learning techniques.

---


## 🚀 Features

- Built with **TensorFlow** and **Keras**
- Uses **Convolutional**, **Pooling**, and **Fully Connected Layers**
- Implements **Image Augmentation** using `ImageDataGenerator`
- Trains and validates on separate datasets
- Visualizes accuracy and loss trends

---

## 🧩 Model Architecture

1. **Input Layer:** Accepts images of shape `(64, 64, 3)`  
2. **Convolutional Layers:** Feature extraction using `Conv2D`  
3. **Pooling Layers:** Reduces dimensionality using `MaxPooling2D`  
4. **Flattening:** Converts feature maps into a 1D vector  
5. **Fully Connected Layers:** Classification via dense layers  
6. **Output Layer:** Activation = `sigmoid` or `softmax` (depending on classes)

---

## ⚙️ Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/Gauravyb1325/Animal_predictor.git
   cd Animal_predictor
2. **Create a virtual environment**
   ```bash
   conda create -n tf python=3.10
   conda activate tf
3. **Install dependencies**
   ```bash
   pip install tensorflow keras numpy matplotlib scipy
4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook

---

## 📊 Training

Run the notebook and execute all cells sequentially to train the CNN:
  ```bash
  cnn.fit(x=training_set, validation_data=test_set, epochs=25)
  ```
---

## 📈 Model Performance

| Metric                  | Value                                         |
| ----------------------- | --------------------------------------------- |
| **Training Accuracy**   | ~90%                                          |
| **Validation Accuracy** | ~80%                                          |
| **Training Loss**       | Decreases steadily                            |
| **Validation Loss**     | Shows good generalization without overfitting |

---

## 🧠 Results

- Model achieves high accuracy on training and validation datasets.
- The accuracy and loss graphs can be visualized within the notebook.
- Minimal overfitting observed due to image augmentation.

---

## 📸 Sample Outputs

<img width="1200" height="721" alt="Screenshot 2025-11-08 184300" src="https://github.com/user-attachments/assets/51189249-c12b-4fe9-a185-e8617535dc3d" />
<img width="1097" height="389" alt="Screenshot 2025-11-08 184317" src="https://github.com/user-attachments/assets/c02c947c-415f-44ad-b462-6382e33376c2" />

- Testing Image 1
  ![cat_or_dog_1](https://github.com/user-attachments/assets/3d8bbde4-1962-4a2d-9c6d-ebbd10c35c18)
- Result 1
  <img width="1222" height="382" alt="image" src="https://github.com/user-attachments/assets/038aba71-3d4b-4bb6-8df1-88892936ea82" />
- Testing Image 2
  ![cat_or_dog_2](https://github.com/user-attachments/assets/848601be-7a13-4edc-af0b-1cc96d9e0d84)
- Result 2
  <img width="1233" height="392" alt="image" src="https://github.com/user-attachments/assets/5f6e1973-492d-430f-8b98-37d3b45f489d" />

---

## 🧰 Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- SciPy

---

## 👨‍💻 Author

Gaurav Yadav
- Email: gauravyb1325@gmail.com
- Mob. No.: +91 9918632286
