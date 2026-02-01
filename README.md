# Google Maps Flutter App 🚀

A production-ready Flutter application that integrates Google Maps, Firebase Authentication, and Sqflite for offline-first data storage.  
Built using Clean Architecture and BLoC/Cubit to ensure scalability, maintainability, and high performance.

## ✨ Features
- Google Maps integration
- Real-time location tracking
- Firebase Authentication (Login/Register)
- Offline support with Sqflite
- Local caching & data sync
- Clean Architecture
- BLoC/Cubit state management

## 🛠️ Tech Stack
Flutter • Dart • Google Maps API • Firebase • Sqflite • BLoC/Cubit

## 🏗️ Architecture
The project follows Clean Architecture with clear separation of concerns:
Presentation → Business Logic → Data → Local Storage

## 📂 Project Structure

/
├── android/               # Android native code
├── ios/                   # iOS native code
├── web/                   # Web support files
├── windows/               # Windows support files
├── lib/                   # Main Flutter code
│   ├── main.dart          # App entrypoint
│   ├── app_router.dart    # Handles app navigation / routes
│   ├── core/              # Constants, helpers, utils
│   ├── data/              # Models, repositories, services
│   ├── business_logic/    # Cubits / Blocs
│   ├── presentation/      # Screens & widgets
│   └── database/          # Sqflite local storage
├── assets/                # Images & other assets
│   └── images/
├── test/                  # Unit & widget tests
├── pubspec.yaml           # Dependencies & metadata
├── README.md              # Project documentation
└── .gitignore             # Files ignored by git

## 📸 Screenshots

### Map Screen
<p align="center">
  <img src="assets/screenshots/map.png" width="250"/>
</p>

### Login Screen
<p align="center">
  <img src="assets/screenshots/login.png" width="250"/>
</p>

### Offline Data Screen
<p align="center">
  <img src="assets/screenshots/offline.png" width="250"/>
</p>

> **Note:** Replace the above images with actual screenshots from your project.

---

## 🚀 Getting Started

### Install dependencies
```bash
flutter pub get
```

### Run the app
```bash
flutter run
```

### Requirements
- Flutter 3.x
- Dart 3.x
- Android Studio / VS Code
- Google Maps API Key
- Firebase project configured

## 👨‍💻 Author

Mohamed Ebrahim  
Flutter Developer | Clean Architecture | BLoC | Firebase  
📧 Email: me3966944@email.com  
🔗 GitHub: https://github.com/MohamedEbrahim10  
🔗 LinkedIn: (http://linkedin.com/in/mohamed-ebrahim-02095b381)