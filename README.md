# Oral Cancer Detection Using Deep Learning

## Project Overview
This project uses Deep Learning and Transfer Learning techniques to detect oral cancer from oral cavity images. It uses pre-trained CNN architectures such as **ResNet152V2 and MobileNet** to classify images into cancerous and non-cancerous categories.

The application provides a simple web interface built with Flask, allowing users to upload oral images and receive prediction results.

## Key Features
- Oral cancer detection using Deep Learning.
- Image classification into cancerous and non-cancerous categories.
- Transfer Learning using ResNet152V2 and MobileNet.
- Image processing using OpenCV.
- Flask-based web application for image uploads and predictions.
- Model performance evaluation and comparison.

## Technologies Used
- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Models:** ResNet152V2, MobileNet
- **Image Processing:** OpenCV
- **Web Framework:** Flask
- **Environment:** Anaconda
- **IDE:** VS Code / Jupyter Notebook

## Project Structure

```text
Oral Cancer Detection using Deep Learning/
│
├── App/
│   ├── app.py
│   ├── templates/
│   ├── static/
│   └── model files
│
├── Dataset/
├── Model Training/
└── README.md
```

*Note: Adjust the folder structure according to your actual repository.*

## Installation and Execution

### Step 1: Create a Conda Environment

Open Anaconda Prompt and execute:

```bash
conda create -n major python==3.10.12
```

Type `y` when prompted to confirm.

### Step 2: Activate the Environment

```bash
conda activate major
```

### Step 3: Navigate to the Application Directory

```bash
cd "C:\Users\rajes\OneDrive\Desktop\major project\Oral Cancer Detection using Deep Learning\App"
```

### Step 4: Run the Application

```bash
python app.py
```

The Flask application will start. Open the local URL displayed in the terminal in your web browser.

## Working Flow

1. Upload an oral cavity image through the web application.
2. The uploaded image is processed before prediction.
3. The trained Deep Learning model analyzes the image.
4. The application predicts whether the image belongs to the cancerous or non-cancerous category.
5. The prediction result is displayed on the web interface.

## Model Performance

The project explores two pre-trained architectures:

- **ResNet152V2:** 100% accuracy (reported project result).
- **MobileNet:** 98% accuracy (reported project result).

*Note: These are experimental results from this project's evaluation and should not be interpreted as clinical diagnostic performance.*

## Future Enhancements
- Improve model generalization using larger and more diverse datasets.
- Explore additional CNN architectures.
- Enhance the user interface.
- Deploy the application on a cloud platform.

## Disclaimer
This project is developed for academic and educational purposes only. It is not intended to replace professional medical examination or diagnosis.
