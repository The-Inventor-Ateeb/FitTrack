# FitTrack AI – Smart Fitness & Workout Companion 💪

FitTrack AI is an Android-based fitness application designed to help users manage their fitness journey through workout guidance, diet plans, fitness activity tracking, and an AI-assisted fitness chatbot.

The application provides a user-friendly interface where users can explore exercises, select fitness goals, view workout routines, and access general fitness and nutrition guidance.

## ✨ Features

- **User Authentication:** Login, registration, and forgot password screens.
- **Personalized Onboarding:** Set up your fitness profile and preferences.
- **Fitness Goals:** Choose from muscle building, strength development, calisthenics, general fitness, flexibility, and endurance.
- **Workout Library:** Explore exercises across different categories.
- **Exercise Search & Filtering:** Find exercises by name and category.
- **Exercise Details:** View individual exercise information.
- **Diet Plans:** Explore weekly diet and nutrition guidance.
- **AI Fitness Assistant:** Get automated responses to fitness-related questions.
- **Progress Tracking:** View workout activity charts and workout history.
- **User Profile:** Manage personal fitness information.
- **Modern UI:** Clean Android interface with bottom navigation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Application development |
| XML | User interface design |
| Android Studio | Development environment |
| Firebase Authentication | Authentication integration |
| Firebase Firestore | Cloud database integration |
| Firebase Storage | Included dependency; feature integration pending |
| Material Components | UI components |
| Glide | Image loading |
| Lottie | Animations |
| MPAndroidChart | Progress charts |
| SharedPreferences | Local data storage |
| DuckDuckGo Instant Answer API | Live answer lookup for chatbot |

## 📱 Application Modules

1. Splash Screen
2. Login & Registration
3. Forgot Password
4. User Onboarding
5. Fitness Goal Selection
6. Home Dashboard
7. Workout Library
8. Exercise Details
9. Diet Plans
10. AI Fitness Chatbot
11. Progress & Workout History
12. User Profile & Edit Profile

## 📂 Project Structure

```text
FitTrack/
│
├── app/
│   ├── src/main/
│   │   ├── java/com/example/fittrack/
│   │   │   ├── activities/
│   │   │   ├── adapters/
│   │   │   ├── fragments/
│   │   │   ├── models/
│   │   │   ├── utils/
│   │   │   └── MainActivity.java
│   │   │
│   │   ├── res/
│   │   │   ├── drawable/
│   │   │   ├── layout/
│   │   │   ├── menu/
│   │   │   └── values/
│   │   │
│   │   └── AndroidManifest.xml
│   │
│   └── build.gradle.kts
│
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Android Studio
- JDK compatible with the project's Gradle configuration
- Android SDK
- Internet connection

### Installation Steps

1. Clone the repository:

```bash
git clone https://github.com/The-Inventor-Ateeb/FitTrack-AI.git
```

2. Open the project in Android Studio.
3. Wait for Gradle Sync to complete.
4. Configure Firebase and add the required `google-services.json` file if using Firebase services.
5. Connect an Android device or start an emulator.
6. Click the Run button to launch the application.

## 🤖 AI Fitness Assistant

FitTrack AI includes a built-in fitness chatbot that provides general guidance related to:

- Workout techniques
- Calisthenics
- Exercise routines
- Warm-up exercises
- General nutrition guidance

The current assistant uses the DuckDuckGo Instant Answer API for live answer lookups, along with a rule-based response system as a fallback.

**Note:** The current chatbot is an AI-assisted feature and does not use a dedicated large language model (LLM).

## 🔥 Firebase Integration

The project includes Firebase dependencies for:

- Firebase Authentication
- Cloud Firestore
- Firebase Storage (dependency included; feature integration pending)

Firebase configuration is required to enable the corresponding cloud services.

## 🎯 Project Objective

The main objective of FitTrack AI is to make fitness guidance more accessible by combining workout resources, nutrition guidance, progress visualization, and an AI-assisted chat interface in one Android application.

## 🚀 Future Improvements

- Integration with a dedicated AI language model.
- Real-time workout data synchronization.
- Advanced fitness analytics.
- Personalized workout recommendations.
- Push notifications and workout reminders.
- Integration with wearable fitness devices.

## 👨‍💻 Developer

**Muhammad Ateeb ur Rehman**

BS Computer Science Student  
Android App Developer | Web Developer | Exploring AI

## 📄 License

This project is developed for educational and portfolio purposes.

An MIT License may be added in the future if the project is intended for open-source distribution.
