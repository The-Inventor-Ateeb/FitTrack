# FitTrack AI – Smart Fitness & Workout Companion 💪

FitTrack AI is an Android-based fitness application designed to help users manage their fitness journey through personalized workout guidance, diet plans, fitness progress tracking, and an AI-powered fitness assistant.

The application provides a user-friendly interface where users can explore exercises, select fitness goals, view workout routines, and get general fitness and nutrition guidance.

## ✨ Features

- **User Authentication:** Login, registration, and forgot password screens.
- **Personalized Onboarding:** Set up your fitness profile and preferences.
- **Fitness Goals:** Choose from muscle building, strength development, calisthenics, general fitness, flexibility, and endurance.
- **Workout Library:** Explore exercises across different categories.
- **Exercise Search & Filtering:** Find exercises by name and category.
- **Exercise Details:** View individual exercise information.
- **Diet Plans:** Explore weekly diet and nutrition guidance.
- **AI Fitness Assistant:** Ask fitness-related questions and receive automated guidance.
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
| Firebase Storage | Storage dependency |
| Material Components | UI components |
| Glide | Image loading |
| Lottie | Animations |
| MPAndroidChart | Progress charts |
| SharedPreferences | Local user data storage |
| DuckDuckGo Instant Answer API | Live answer lookup for AI assistant |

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
- JDK 11 or compatible Gradle JDK
- Android SDK
- Internet connection

### Steps

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/FitTrack-AI.git
```

2. Open the project in Android Studio.

3. Wait for Gradle Sync to complete.

4. Configure Firebase if you want to use Firebase services.

5. Connect an Android device or start an emulator.

6. Click the Run button to launch the application.

## 🤖 AI Assistant

FitTrack AI includes a built-in fitness chatbot that provides general guidance related to:

- Workout techniques
- Calisthenics
- Exercise routines
- Warm-up exercises
- General nutrition guidance

The current assistant uses DuckDuckGo Instant Answer API for live answer lookups and a rule-based fitness response system as a fallback. It is not a full large-language-model chatbot.

## 🔥 Firebase Integration

The project includes Firebase Authentication, Cloud Firestore, and Firebase Storage dependencies.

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

This project is intended for educational and portfolio purposes. An MIT License can be added if you wish to distribute it under that license.
