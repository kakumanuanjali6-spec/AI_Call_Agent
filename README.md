# 🤖 AI Call Agent – Intelligent AI-Based Voice Sales Assistant

## 📌 Project Overview

AI Call Agent is an intelligent voice-based sales assistant developed using Python, Flask, and Twilio. It automates student interactions through AI-powered voice conversations, answers course-related questions, explains training programs, and helps students book free demo sessions.

The system is designed to provide a personalized and interactive calling experience with automated conversation management and student booking functionality.

## 🚀 Key Features

- **Automated Voice Calling:** Makes outbound calls using Twilio.
- **AI-Based Conversations:** Handles student queries through intelligent question detection and response generation.
- **Course Information:** Provides details about Python Full Stack, Java Full Stack, and other training programs.
- **Smart FAQ System:** Answers frequently asked questions about fees, placements, course duration, internships, and certifications.
- **Sales Intelligence:** Uses structured conversation flows to understand student interests and handle common objections.
- **Demo Slot Booking:** Allows students to select courses and book demo sessions.
- **Student Management:** Stores student booking details using JSON.
- **Web Dashboard:** Provides a simple interface to initiate calls and monitor call status.
- **Simulation Mode:** Supports testing the calling workflow without placing a real outbound call.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | Web application and API |
| Twilio | Voice calling integration |
| Google Generative AI | AI integration dependency |
| HTML | Frontend structure |
| CSS | UI styling |
| JavaScript | Frontend interactions |
| JSON | Student booking storage |
| python-dotenv | Environment configuration |

## 📂 Project Structure

```text
AI_Call_Agent/
│
├── app.py
├── call.py
├── booking_system.py
├── course_booking.py
├── knowledge_base.py
├── question_answerer.py
├── sales_intelligence.py
├── requirements.txt
├── .env.example
├── .gitignore
│
├── static/
│   ├── app.js
│   └── style.css
│
└── templates/
    └── index.html
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/kakumanuanjali6-spec/AI_Call_Agent.git
```

### 2. Navigate to Project Folder

```bash
cd AI_Call_Agent
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project directory.

Add your own credentials:

```env
BASE_URL=your_public_webhook_base_url
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_FROM_NUMBER=your_twilio_phone_number
VOICE_WEBHOOK_URL=your_voice_webhook_url
SIMULATE_MODE=true
```

Never upload your actual `.env` file or API credentials to GitHub.

### 7. Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000/dashboard
```

*Note: Configure the Twilio webhook and public endpoint before testing real outbound calls.*

## 🎯 Project Objective

The main objective of this project is to automate student communication and course enrollment interactions using an intelligent voice assistant. It reduces manual calling efforts, provides instant course information, and simplifies demo session booking.

## 🔮 Future Enhancements

- Multilingual voice interaction.
- Advanced conversational AI integration.
- Database integration for student records.
- Call analytics and reporting dashboard.
- Improved speech recognition and natural language understanding.

## 👩‍💻 Developer

**Anjali Kakumanu**

GitHub: https://github.com/kakumanuanjali6-spec

## 📜 License

This project is developed for educational and learning purposes.
