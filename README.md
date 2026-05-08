# AI Body Fat Prediction System

A modern, futuristic, and highly interactive AI-powered web application for predicting body fat percentage using Machine Learning.

![BodyFat AI](https://img.shields.io/badge/AI-Powered-blue)
![ML](https://img.shields.io/badge/ML-Random%20Forest-green)
![Frontend](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-orange)

## Features

- **AI-Powered Prediction**: Uses Random Forest Regressor trained on 252 real body composition records
- **Interactive Dashboard**: Beautiful data visualizations with Chart.js
- **Real-time Analysis**: Instant body fat percentage prediction
- **Health Insights**: Personalized fitness category and health suggestions
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Modern UI**: Dark futuristic theme with glassmorphism, neon highlights, and smooth animations

## Dataset

The model is trained on the classic Body Fat dataset containing:
- 252 records
- 13 input features (Age, Weight, Height, Neck, Chest, Abdomen, Hip, Thigh, Knee, Ankle, Biceps, Forearm, Wrist)
- Target: Body Fat Percentage

## Model Performance

- **Algorithm**: Random Forest Regressor (200 estimators)
- **R² Score**: 0.664 (66.4%)
- **Mean Absolute Error**: 3.28%
- **Most Important Feature**: Abdomen circumference (72.3% importance)

## Project Structure

```
bodyfat-prediction/
├── index.html          # Main website file (single file solution)
├── README.md           # This file
└── assets/             # (Optional) Images and additional resources
```

## How to Deploy on GitHub Pages

1. **Create a new repository** on GitHub
2. **Upload `index.html`** to the repository
3. **Go to Settings > Pages**
4. **Select source**: Deploy from a branch → main branch → root folder
5. **Your site will be live** at `https://yourusername.github.io/repository-name`

## How to Use

1. Open the website
2. Navigate to the **Prediction** section
3. Enter your body measurements:
   - Age (years)
   - Weight (lbs)
   - Height (inches)
   - Body circumferences (cm): Neck, Chest, Abdomen, Hip, Thigh, Knee, Ankle, Biceps, Forearm, Wrist
4. Click **"Predict Body Fat %"**
5. View your results with:
   - Predicted Body Fat Percentage
   - Fitness Category (Essential/Athletic/Fitness/Average/Obese)
   - Personalized Health Suggestion

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript
- **Charts**: Chart.js
- **Icons**: Font Awesome
- **Fonts**: Google Fonts (Poppins, Inter)
- **ML Model**: Random Forest Regressor (trained in Python, deployed as client-side JS)

## Team

- **Group**: 32
- **Subject**: AI For All
- **Project**: Body Fat Prediction System

## License

This project is for educational purposes.

---

**Live Demo**: [GitHub Pages Link]
