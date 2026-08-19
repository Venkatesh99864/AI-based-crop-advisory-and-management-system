# Ai_based_crop_advisory_and_management_system_project
farmer friendly web application


here is the link of bth models
https://drive.google.com/drive/folders/18GU3ziS5UAVw4MMjMB6Pcd-igVN5sMlz?usp=sharing


here is the link of website
https://electric-motor-temperature-prediction-stbv.onrender.com




Farmer Friendly App 

A comprehensive, AI-powered agricultural assistant designed to empower farmers with data-driven decision-making.


📖 Overview

Farmer Friendly App is an integrated web platform that bridges the gap between advanced agricultural technology and everyday farming. It leverages Machine Learning, Deep Learning, and Generative AI to solve critical challenges faced by farmers:

Uncertainty in crop selection.

Delayed disease identification.

Lack of personalized advisory.

Language barriers.

By processing inputs like soil type, location, and leaf images, the app provides real-time, actionable insights in the farmer's local language.



🚀 Key Features

1. 🌱 Smart Crop Recommendation

Function: Suggests the most suitable crop to grow based on soil type, season, location, and budget.

Technology: Decision Tree Classifier (Scikit-learn).

Innovation: Includes a "Simulation Mode" that intelligently estimates N-P-K values based on soil and season if laboratory data is unavailable.

2. 🦠 Plant Disease Detection

Function: Diagnoses plant diseases instantly from uploaded leaf images.

Technology: Custom Convolutional Neural Network (CNN) built with TensorFlow/Keras.

Classes Supported: Healthy, Powdery Mildew, Rust.

Accuracy: High accuracy on validation sets.

3. 🧪 AI Fertilizer Advisory

Function: Generates a personalized fertilizer plan and treatment steps based on the detected disease and crop type.

Technology: Generative AI (Llama-3 via Groq API).

Output: Concise, actionable steps (chemical & organic options).

4. ☁️ Real-Time Weather Forecast

Function: Provides current weather conditions and a 14-day forecast for any location.

Technology: WeatherAPI.com Integration.

Data Points: Temperature, Humidity, Rainfall, Wind Speed.

5. 🤖 Multilingual AI Chatbot

Function: A 24/7 virtual assistant answering farming queries.

Languages: English, Hindi, Telugu, Gujarati.

Guardrails: Strictly restricted to agricultural topics to ensure professional use.

🛠 Technical Architecture

Tech Stack

Component

Technology

Backend

Python, Flask

Frontend

HTML5, Tailwind CSS, JavaScript (Vanilla)

Machine Learning

Scikit-learn (Decision Tree)

Deep Learning

TensorFlow / Keras (CNN)

Generative AI

Groq API (Llama-3-8B Model)

Weather Data

WeatherAPI.com

MLOps

MLflow (Experiment Tracking), Docker (Containerization)

Data Flow

User Input: Farmer submits data (text/image) via the Web UI.

Processing: Flask server routes the data to the appropriate ML/DL model or API.

Inference: Models generate predictions (e.g., "Rice" or "Rust").

Enhancement: GenAI generates detailed advice based on the prediction.

Response: The final result is translated and displayed to the user.



<img width="1920" height="870" alt="image" src="https://github.com/user-attachments/assets/59191aaa-c631-48cc-942f-48147b377573" />
<img width="1915" height="793" alt="image" src="https://github.com/user-attachments/assets/9054ad01-7121-4361-b9f3-b251ed86f2c2" />






🔮 Future Scope

IoT Integration: Connecting real-time soil moisture sensors for automatic data input.

Mobile App: Developing a React Native version for easier field access.

Marketplace: Adding a feature for farmers to sell produce directly to buyers.

Community Forum: A space for farmers to share tips and solutions.
