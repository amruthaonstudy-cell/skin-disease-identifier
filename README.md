# Skin Disease Detection by Image Upload using Image Processing

---

## 1. Title of the Project

**Skin Disease Detection by Image Upload using Image Processing**

---

## 2. Introduction

Skin diseases are among the most common health problems worldwide. Early identification is crucial for effective treatment, yet access to dermatologists may be limited — especially in rural or remote areas — and manual examination can be time-consuming. This project proposes an intelligent system where a user uploads a skin image through a web interface, and artificial intelligence analyzes visual patterns to predict the most probable disease. The system acts as a preliminary screening tool designed to support medical professionals and raise awareness among users, bridging the gap between everyday smartphone cameras and specialized medical diagnostics.

---

## 3. Problem Statement

Many people ignore early symptoms of skin conditions or cannot immediately consult specialists due to geographic, financial, or scheduling constraints. Traditional dermatological diagnosis requires significant time and expert availability. There is a clear need for a fast, automated, image-based system that can:

- Provide quick initial assessment of skin lesions
- Reduce dependency on immediate expert availability
- Help spread awareness about common skin diseases
- Support doctors with additional AI-generated insights

This system is not intended to replace dermatologists, but to act as a first-line screening and educational tool.

---

## 4. Objectives of the Project

The primary objectives of this project are:

- **To accept skin images uploaded by users** through an intuitive drag-and-drop web interface
- **To preprocess and enhance the image** using advanced image processing techniques (denoising, contrast enhancement, color normalization)
- **To identify the infected region** via automated lesion segmentation algorithms
- **To classify the disease using AI/ML** by combining deep learning classification with large language model (LLM) analysis
- **To display prediction with confidence level** so users understand the reliability of the result
- **To recommend medical consultation** with clear next-step guidance for every prediction

---

## 5. Scope of the Project

The system can be useful in multiple domains:

| Domain | Application |
|--------|-------------|
| **Clinics & Hospitals** | Quick preliminary screening before specialist consultation |
| **Telemedicine** | Remote initial assessment for patients in distant locations |
| **Rural / Remote Healthcare** | Supporting healthcare workers where dermatologists are unavailable |
| **Academic Research** | Dataset collection, model benchmarking, and educational demonstrations |
| **Personal Awareness** | Helping individuals identify when to seek professional care |

> **Limitation:** This system is not a replacement for a certified dermatologist. All predictions are for educational and screening purposes only.

---

## 6. Proposed System

The system follows a 6-step pipeline from upload to result:

```
Step 1: User uploads skin image
    |
Step 2: Image preprocessing (resize, filtering, normalization)
    |
Step 3: Segmentation to isolate lesion region
    |
Step 4: Feature extraction (color, shape, texture)
    |
Step 5: Classification using AI / trained model
    |
Step 6: Display disease name, probability, and recommendation
```

### Step 1 — Image Upload
Users upload skin images via a responsive web interface supporting drag-and-drop and click-to-select. Supported formats: PNG, JPG, JPEG, WEBP, HEIC (up to 8 MB).

### Step 2 — Image Preprocessing
Every uploaded image undergoes rigorous preprocessing:
- **Letterbox Resize**: Preserves aspect ratio with white padding to prevent lesion distortion
- **Gaussian Denoising**: Reduces camera noise using a 5x5 kernel
- **CLAHE Enhancement**: Adaptive histogram equalization in LAB color space for improved lesion visibility
- **Color Normalization**: Per-channel histogram stretching to normalize varying lighting conditions

### Step 3 — Lesion Segmentation
The system attempts to isolate the lesion from healthy skin using:
- Otsu thresholding for automatic binary classification
- Morphological closing to fill small holes
- Contour detection to extract the largest connected region (assumed lesion)

### Step 4 — Feature Extraction
Key visual features are extracted for analysis:
- **Texture Features**: Local Binary Pattern (LBP) entropy, contrast, asymmetry
- **Color Features**: Mean RGB values, red/blue ratio (indicator for melanoma)
- **Shape Features**: Lesion coverage percentage, boundary circularity

### Step 5 — Disease Classification
Two complementary classification approaches:
1. **Google Gemini AI (Primary)**: Analyzes the preprocessed image using the Gemini 1.5 Flash model with a medical system prompt, returning disease name and recommendation
2. **Trained TensorFlow Model (Optional)**: EfficientNetB0-based classifier trained on user's dataset, providing confidence scores across disease categories

### Step 6 — Result Display
The frontend displays:
- Predicted disease name
- Recommended next step (what to do)
- Confidence scores (when ML model is available)
- Image processing metadata (texture, color features)
- Segmented lesion visualization (when OpenCV is available)
- Medical disclaimer

---

## 7. Methodology

The project follows a standard machine learning and software engineering pipeline:

1. **Dataset Collection**
   - Organize labeled skin images into class folders under `dataset/`
   - Supported public datasets: HAM10000, ISIC 2018, custom collections

2. **Data Preparation**
   - Run `setup_dataset.py` to initialize folder structure
   - Run `prepare_ham10000.py` or `prepare_isic2018.py` to convert public datasets
   - Images are validated and organized by disease category

3. **Model Training**
   - Run `train_model.py` to train an EfficientNetB0 classifier
   - Transfer learning from ImageNet weights
   - Data augmentation: random flip, rotation, zoom
   - Validation split: 80% train / 20% validation
   - Output: `model/skin_model.keras` + `model/class_names.json`

4. **Backend Development**
   - Flask web server handles image uploads and API requests
   - `image_processing.py` performs preprocessing and feature extraction
   - Google Gemini AI provides intelligent dermatological analysis
   - SQLite database stores analysis history

5. **Frontend Development**
   - Responsive HTML/CSS/JS interface with Tailwind CSS
   - Drag-and-drop upload with image preview
   - Real-time loading states and animated results
   - Error handling with user-friendly messages

6. **Validation & Testing**
   - Upload test images to verify end-to-end pipeline
   - Check `/health` endpoint for system status
   - Review SQLite database for successful/failed analyses

---

## 8. Possible Disease Categories

The system is designed to recognize the following disease categories (aligned with HAM10000 and ISIC datasets):

| Category | Description |
|----------|-------------|
| **Melanoma** | Most serious form of skin cancer; develops in melanocytes |
| **Basal Cell Carcinoma (BCC)** | Most common skin cancer; slow-growing, rarely metastasizes |
| **Actinic Keratoses** | Precancerous scaly patches caused by sun damage |
| **Benign Keratosis-like Lesions** | Non-cancerous growths (seborrheic keratosis, etc.) |
| **Dermatofibroma** | Common benign skin nodule |
| **Melanocytic Nevus** | Common mole; usually benign |
| **Vascular Lesion** | Blood vessel-related skin marks (angiomas, etc.) |
| **Eczema** | Inflammatory skin condition causing itchy, dry patches |
| **Psoriasis** | Autoimmune condition causing rapid skin cell buildup |
| **Ringworm / Fungal Infections** | Contagious fungal skin infections |

Additional categories can be added by creating new folders in `dataset/` and retraining the model.

---

## 9. Tools & Technologies Used

### Hardware Requirements
- Computer / Laptop (Windows, macOS, or Linux)
- Mobile camera (optional — for capturing test images)
- Minimum 4 GB RAM (8 GB recommended for training)

### Software Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Language** | Python 3.10+ | Backend logic and ML pipeline |
| **Web Framework** | Flask 3.0.3 | REST API and web server |
| **AI Engine** | Google Gemini 1.5 Flash | Intelligent image analysis |
| **AI SDK** | google-genai | Official Google GenAI Python SDK |
| **ML Framework** | TensorFlow / Keras | Deep learning model training |
| **Image Processing** | PIL/Pillow, OpenCV | Image preprocessing and analysis |
| **Database** | SQLite | Analysis history storage |
| **Frontend** | HTML5, Tailwind CSS, JavaScript | Responsive user interface |
| **Environment** | python-dotenv | Configuration management |

---

## 10. Expected Outcome

Upon successful implementation, the system delivers:

- **Automatic prediction** of possible skin diseases from uploaded photographs
- **Faster preliminary diagnosis** compared to traditional waiting periods
- **Reduced dependency** on immediate expert availability for initial screening
- **Easy-to-use upload interface** accessible from any device with a web browser
- **Educational value** by raising awareness about skin disease visual patterns
- **Data persistence** through SQLite history tracking and CSV export for research

---

## 11. Future Enhancements

Planned improvements for subsequent versions:

- **Mobile Application**: Native Android/iOS app for camera-based instant analysis
- **Larger Disease Database**: Integration with more comprehensive dermatology datasets
- **Cloud-Based Hospital Integration**: API endpoints for electronic health record (EHR) systems
- **Real-Time Severity Estimation**: ABCDE rule scoring (Asymmetry, Border, Color, Diameter, Evolving)
- **Doctor Consultation Booking**: Direct integration with telemedicine platforms
- **Multi-Image Analysis**: Support for uploading multiple angles of the same lesion
- **Progress Tracking**: Time-series comparison of lesion changes over repeated uploads

---

## 12. Conclusion

This project demonstrates how artificial intelligence and image processing can assist in the early detection of skin diseases. By providing quick, accessible predictions from smartphone-captured images, the system improves public awareness and helps users seek timely medical advice. The combination of classical image processing (segmentation, feature extraction) with modern generative AI creates a robust preliminary screening pipeline that can support healthcare professionals and empower patients alike.

While the system is not a substitute for professional medical diagnosis, it serves as a valuable first step in dermatological assessment — particularly in settings where specialist access is limited. With continued development, mobile deployment, and expanded datasets, this technology has the potential to make a meaningful impact on global skin health awareness and early disease detection.

---

## Setup & Running Instructions

### Quick Start

```powershell
cd "c:\Users\sridhar\Documents\disease folder"
.\.venv\Scripts\python.exe app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

### Environment Variables

Create `.env` in the project root:

```env
GEMINI_API_KEY=your_real_gemini_api_key_here
GEMINI_MODEL=gemini-1.5-flash
```

Get your API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

### Optional: Advanced Image Processing

```powershell
.\.venv\Scripts\pip.exe install opencv-python numpy
```

Enables lesion segmentation, texture analysis, and edge detection.

### Optional: Train Your Own Model

```powershell
.\.venv\Scripts\pip.exe install tensorflow
.\.venv\Scripts\python.exe setup_dataset.py
# Add images to dataset/<class>/ folders
.\.venv\Scripts\python.exe train_model.py
```

---

> **Medical Disclaimer:** This tool is for educational purposes only and is not a medical diagnosis. Always consult a qualified dermatologist or healthcare professional for symptoms, pain, spreading rash, bleeding, fever, or changing moles.
