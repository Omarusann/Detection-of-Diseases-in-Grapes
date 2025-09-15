# Grapes Disease Detection using Transfer Learning

Grapevine diseases can cause significant production losses, ranging from 5% to 80% (e.g., 23,132 tons in Mexico). Early detection of symptoms is critical to preventing the spread and avoiding major economic losses.

This project proposes the use of Convolutional Neural Networks (CNNs) for the automatic diagnosis of grapevine diseases through image analysis. The system is designed to identify the most common diseases: Black Rot, Esca, and Leaf Blight.

The main objective is to reduce crop losses, improve product quality, and provide an accessible tool for farmers.

---

## Materials and Methods

* **Image Preprocessing**: Images were resized to **128x128 pixels** and normalized to a **[0,1]** range to improve model stability and performance.
* **Data Augmentation**: To prevent overfitting, random rotations, zoom, contrast adjustments, and horizontal flips were applied to the images.
* **Model Architecture**: The project utilizes a **MobileNetV2 Large** model due to its efficiency, speed, and high accuracy.
* **Activation Functions**: **ReLU** was used in the hidden layers to capture non-linearities, while **Softmax** was used in the output layer to convert the results into probabilities.
* **Training and Evaluation**: The model was trained for **10 epochs** with a **batch size of 32**. A **5-fold cross-validation** approach was used for robust model evaluation.
