Age and Gender Prediction using Deep Learning

This project implements a Convolutional Neural Network (CNN) based deep learning model to predict Age Group and Gender from facial images. The model is trained using Python, TensorFlow/Keras, and OpenCV with strong performance in gender classification and fair accuracy in age group prediction.

Dataset : https://www.kaggle.com/datasets/jangedoo/utkface-new

Features

Predicts Age Group (0–10, 11–20, 21–30, etc.)

Predicts Gender (Male/Female)

Uses Convolutional Neural Networks (CNNs) for robust image feature extraction.

Includes training and validation graphs for accuracy & loss visualization.

Tested on real-world images with consistent results.

Tech Stack

Programming Language: Python

Deep Learning Frameworks: TensorFlow, Keras

Image Processing: OpenCV

Visualization: Matplotlib

Dataset: Publicly available age and gender face datasets (Adience / UTKFace / custom dataset)

Project Structure
├── dataset/            
├── models/               
├── src/                   
│   ├── preprocessing.py   
│   ├── model.py           
│   ├── train.py           
│   ├── predict.py          
├── results/               
├── README.md 

How to Run

Clone the Repository

git clone https://github.com/your-username/age-gender-prediction.git
cd age-gender-prediction

Install Dependencies

pip install -r requirements.txt


Train the Model

python src/train.py


Test Prediction on an Image

python src/predict.py --image sample.jpg


Results

Gender Accuracy: ~94% (Validation)

Age Group Accuracy: ~68% (Validation)

Example Predictions:

Input Image	Prediction

	Predicted Age: 21-30, Gender: Male

	Predicted Age: 21-30, Gender: Male

Training Graphs:

🚀 Future Enhancements

Use transfer learning (ResNet, VGGFace, MobileNet) for improved accuracy.

Add Grad-CAM visualization for interpretability.

Deploy as a Flask/Django web app or convert to TensorFlow Lite for mobile devices.

Collect a more diverse dataset to improve age classification.


References

TensorFlow Documentation

Keras Documentation

Levi, G., & Hassner, T. (2015). "Age and Gender Classification Using Convolutional Neural Networks." CVPRW.
