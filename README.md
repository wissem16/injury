# Injury Predictor

An AI-powered web application for predicting sports injury risks and recovery times using machine learning algorithms trained on sports medicine data.

## 🏥 Overview

Injury Predictor helps sports professionals, coaches, and medical staff assess injury risks for athletes using advanced analytics. The application takes player data (age, height, weight, injury history, and training intensity) and provides:

- **Injury probability percentage** (0-100%)
- **Risk level classification** (LOW, MODERATE, HIGH, CRITICAL)
- **Predicted recovery time** (if injury occurs)
- **Database storage** of all assessments

## 🚀 Features

- **AI-Powered Predictions**: Uses machine learning models trained on sports medicine data
- **Real-time Risk Assessment**: Get instant injury probability calculations
- **Risk Level Classification**: Visual indicators for different risk levels
- **Recovery Time Estimation**: Predicted recovery days if injury occurs
- **Data Persistence**: All assessments are saved to database for tracking
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🛠️ Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **Backend**: Next.js Server Actions
- **Database**: PostgreSQL with Drizzle ORM
- **AI/ML**: External Python ML API (FastAPI)
- **Icons**: Lucide React

## 🏗️ Project Structure
src/
├── app/
│   ├── actions/
│   │   ├── predict.ts          # ML API integration
│   │   └── database.ts         # Database operations
│   ├── predict/
│   │   └── page.tsx           # Main prediction page (WORKING)
│   ├── result/
│   │   └── page.tsx           # Results page (UI only)
│   ├── prediction/
│   │   └── page.tsx           # Alternative prediction page (UI only)
│   ├── layout.tsx
│   └── page.tsx               # Homepage
├── components/
│   ├── ui/                    # shadcn/ui components
│   ├── player-info-form.tsx   # Main prediction form
│   └── prediction-form.tsx    # Alternative form component
├── server/
│   └── db/                    # Database configuration
└── lib/
    └── utils.ts               # Utility functions

## ⚠️ Current Status

**IMPORTANT**: This is a development version. Currently, **only the `/predict` page has fully working functionality** including:
- ✅ Form submission and validation
- ✅ AI/ML API integration
- ✅ Database storage
- ✅ Real-time predictions
- ✅ Risk level calculations

Other pages (`/`, `/result`, `/prediction`) contain UI elements but lack complete functionality.

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm (recommended) or npm
- PostgreSQL database
- Access to the ML prediction API

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd injury-predictor

2. Install dependencies
   pnpm install
   
3. Environment Setup
  cp .env.example .env

4. Configure environment variables  
  DATABASE_URL="postgresql://..."
# Add other required environment variables

5. Database Setup
  # Start local database (if using Docker)
./start-database.sh

# Push database schema
pnpm db:push

6. Start development server
  pnpm dev

7. Open application Navigate to http://localhost:3000 and go to /predict for the working functionality.

🔮 API Integration
The application integrates with an external ML API hosted at:
https://injury-prediction-5h1a.onrender.com/predict

Request Format
{
  "Player_Age": 25,
  "Player_Weight": 75,
  "Player_Height": 180,
  "Previous_Injuries": 0,
  "Training_Intensity": 5
}
Response Format
{
  "injury_probability": 0.32,
  "predicted_injury": 0,
  "predicted_recovery_time": 2.1
}

Database Schema
The application stores player assessments in PostgreSQL:

CREATE TABLE player_assessment (
  id SERIAL PRIMARY KEY,
  age INTEGER NOT NULL,
  height INTEGER NOT NULL,
  weight INTEGER NOT NULL,
  previous_injury BOOLEAN NOT NULL,
  training_intensity INTEGER NOT NULL,
  injury_probability REAL,
  predicted_injury BOOLEAN,
  predicted_recovery_time REAL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);  

🎯 How to Use
Navigate to /predict (the only fully functional page)
Fill out the player assessment form:
Age (16-50 years)
Height (150-220 cm)
Weight (50-150 kg)
Previous injury history (Yes/No toggle)
Training intensity (1-10 scale)
Click "Get Injury Risk Assessment"
View results including:
Risk level badge (LOW/MODERATE/HIGH/CRITICAL)
Injury probability percentage
Predicted outcome
Estimated recovery time
Data is automatically saved to the database

📊 Risk Level Classification
LOW (0-39%): Minimal injury risk
MODERATE (40-59%): Some caution advised
HIGH (60-79%): Significant risk, monitoring recommended
CRITICAL (80-100%): High risk, immediate attention needed
🔮 Future Development
Complete functionality for all pages
User authentication and profiles
Historical data visualization
Export capabilities
Enhanced ML model accuracy
Mobile app version
🤝 Contributing
This is a development version. Contributions are welcome for:

Completing missing page functionality
Improving ML model integration
Adding new features
Bug fixes and improvements
📄 License
[Add your license information here]

📞 Support
For questions or issues:

Create an issue in the repository
Check the /predict page for working functionality
Review the console logs for debugging information

Note: Remember that currently only the /predict route has complete functionality. Use this page to test and experience the full application workflow.

