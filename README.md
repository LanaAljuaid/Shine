
# Shine – AI-Powered Makeup Recommendation Website
Shine is an AI-driven project designed to help users achieve perfectly coordinated makeup looks based on their outfit colors. The system allows users to upload images of their outfits and facial features. For users who prefer not to upload their face, optional face-shape templates are provided to ensure privacy.

Using AI, Shine analyzes both the outfit colors and the selected face shape to generate personalized makeup recommendations. The result is a cohesive, aesthetically pleasing look that enhances overall appearance.

## 📌 Overview
Shine is an intelligent web platform that provides personalized makeup recommendations based on clothing colors and facial images (or selected preset faces) using **AI and image processing**.  

Users can upload a photo of their outfit and a face image (or choose a preset face), and the system will extract the dominant clothing color, then suggest a makeup look that matches the outfit, skin tone, and preferred makeup style (Natural or Bold).

---

## ✨ Features

- **Accurate clothing color extraction** using a custom AI model (TensorFlow + PyTorch).
- **Makeup template selection** via the internal AMCT algorithm.
- **AI-generated makeup look** that combines outfit color, skin tone, and style (Natural/Bold).
- **Realistic makeup application** using the CSD-MT model while preserving facial details.
- **Privacy options**: upload a real face image or choose a predefined face preset.
- **Style selection**: Natural or Bold, with skin-tone options (Fair, Medium, Dark).
- **Feedback and rating system** to collect user opinions.
- **Local data only**: all ratings are stored in a local MySQL database; no external data sharing.

---

## 🧠 System Workflow

1. **Upload Outfit Image**  
   A custom ML model (TensorFlow + PyTorch) analyzes the image and detects the main clothing color.

2. **Input Preferences**  
   Users choose:
   - Skin tone: **Fair**, **Medium**, or **Dark**  
   - Makeup style: **Natural** or **Bold**

3. **Makeup Generation**  
   The AMCT algorithm combines clothing color, skin tone, and style to generate a reference makeup image.

4. **Makeup Application**  
   An open-source CSD-MT model transfers the generated makeup onto a real or preset face image.

5. **Rating & Feedback**  
   Users rate the result; ratings are stored locally in a MySQL database to improve future recommendations.

---

## 🎯 AI Models Used

- **Custom Outfit Color Extraction Model**  
  Identifies dominant outfit colors from uploaded images.

- **Makeup Transfer Model (CSD-MT)**  
  Based on the *Content-Style Decoupled Makeup Transfer* algorithm  
  Source: CSD-MT GitHub Repository.

- **AMCT (Analyze Makeup Color Template)**  
  Internal algorithm that combines clothing color, skin tone, and makeup type to select the most suitable makeup template.

---

## ⚙️ Local Setup Instructions

### 1️⃣ Environment Setup

1. **Install Anaconda**  
   Download and install Anaconda from the official website.

2. **Open Anaconda Prompt & navigate to the project directory:**

   ```bash
   cd path/to/project


### ⚙️ Local Setup Instructions
1. Install Anaconda

Download and install Anaconda from the official website.

2. Open Anaconda Prompt & Navigate to Project
cd path/to/project

3. Create Conda Environment
conda env create -f environment.yaml

4. Activate Environment
conda activate CSDMT

5. Install PyTorch
conda install pytorch torchvision torchaudio -c pytorch


Verify installation:

python -c "import torch; print(torch.__version__)"

6. Install Gradio
pip install gradio


Verify:

python -c "import gradio; print(gradio.__version__)"

7. Open the Project in VS Code
code .

8. Install Flask

Inside the VS Code terminal:

pip install flask

9. Run the Application
cd quick_start
python app.py

🗄️ XAMPP Setup

Open XAMPP

Start Apache and MySQL

Project Placement

Place the shine folder inside:

C:\xampp\htdocs\

Open in Browser
http://localhost/shine/

##🧰 Technologies Used
- Python

- TensorFlow

- PyTorch

- Flask

- Gradio

- MySQL

- XAMPP

- VS Code

## 🔒 Privacy First

No personal data is uploaded, stored, or shared externally.

Users may select preset face images to avoid uploading real photos.

All ratings and feedback remain local and secure.

## 🧡 Ideal For

Women interested in privacy-friendly, AI-powered, and personalized makeup recommendations tailored to their outfit, skin tone, and style preferences.

## 👩‍💻 Contributors
Lana Aljuaid

Reham Al-Otaibi

Fatimah Al-Zahrani

Asma Al-Asmari
