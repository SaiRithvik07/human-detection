# 👥 Human Detection & Counting using OpenCV (HOG + SVM)

A real-time **Human Detection and Counting System** built using **OpenCV’s HOG (Histogram of Oriented Gradients) + Pre-trained SVM Detector**.

This project detects and counts people from:

- 🖼️ Image files  
- 🎥 Video files  
- 📷 Live Camera / Webcam  

---

## 🚀 Features

- Real-time human detection  
- Person counting  
- Bounding box around each detected person  
- Works with image, video, or webcam  
- Optional output video saving  

---

## 🛠️ Technologies Used

- Python 3  
- OpenCV  
- NumPy  
- Imutils  
- Argparse  

---

## 📂 Project Structure

```
Human-Detection/
│
├── human-detector.py
├── sample_image.jpg
├── sample_video.mp4
└── README.md
```

---

## 🧠 Algorithm Used

This project uses:

### 📌 HOG (Histogram of Oriented Gradients)

Extracts gradient features from images to detect objects based on edge and shape patterns.

### 📌 Pre-trained SVM (Support Vector Machine)

OpenCV provides a default trained human detector:
cv2.HOGDescriptor_getDefaultPeopleDetector()


The detector scans the image at multiple scales to detect humans.

---

## ⚙️ Installation

### 1️⃣ Clone the repository


git clone https://github.com/SaiRithvik07/human-detection.git
cd human-detection


### 2️⃣ Install dependencies


pip install opencv-python numpy imutils


---

## ▶️ How to Run

### 🖼️ Run on Image


python human-detector.py -i image.jpg

---

### 🎥 Run on Video


python human-detector.py -v video.mp4


---

### 📷 Run using Webcam


python human-detector.py -c



Press **Q** to exit.

---

### 💾 Save Output Video


python human-detector.py -v video.mp4 -o output.avi


---

## 📊 Output

- Green bounding box around detected humans  
- Each person labeled as:



person 1
person 2
...



- Displays:
  - `Status : Detecting`
  - `Total Persons : X`

---

## 📸 Example Output

- Real-time detection window  
- Displays:
  - `Status : Detecting`
  - `Total Persons : X`

---

## 🎯 Future Improvements

- Replace HOG with YOLOv8 (more accurate & faster)  
- Add crowd density estimation  
- Add tracking using Deep SORT  
- Convert into a web app using Flask  
- Deploy on edge devices (Raspberry Pi)  

---


