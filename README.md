<div align="center">

# 💊 MediScan

### Smart Medicine Management & QR Code Verification System

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=00BFFF&center=true&vCenter=true&width=650&lines=Smart+Medicine+Management;QR+Code+Generation+%26+Scanning;Firebase+Cloud+Database;Digital+Healthcare+Solution" />

<br/>

![Android](https://img.shields.io/badge/Android-Application-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-Development-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Status](https://img.shields.io/badge/Status-In_Development-blue?style=for-the-badge)

</div>

---

## 📖 Project Overview

MediScan is an Android-based medicine management
application designed to digitize medicine information
and simplify access through QR code technology.

The application provides separate modules for companies,
distributors, dealers and users, with cloud-based
medicine information storage using Firebase Firestore.

---

## 🎯 Project Objectives

- Digitize medicine information.
- Generate and scan medicine QR codes.
- Provide access to medicine details.
- Support medicine expiry information tracking.
- Simplify medicine management across different roles.
- Explore symptom-based medicine information lookup.

---

## ✨ Key Features

- 📱 Android-based mobile application
- 🔍 QR code scanning
- 🏷️ QR code generation and download
- 💊 Medicine information management
- 📅 Medicine expiry date records
- ☁️ Firebase Firestore integration
- 🔐 User login and registration modules
- 👥 Role-based application interfaces
- 🩺 Symptom information lookup

---

## 👥 Application Modules

| Module | Functionality |
|--------|---------------|
| 🏭 Company | Add medicines and generate QR codes |
| 🚚 Distributor | View and scan medicine records |
| 🏪 Dealer | Access medicine information |
| 👤 User | Scan QR codes and view medicine details |
| 🩺 Symptom Checker | Display predefined symptom information |

---

## 🛠️ Technology Stack

<p align="center">

<img src="https://skillicons.dev/icons?i=java,androidstudio,firebase,gradle,git,github&perline=6"/>

</p>

| Technology | Purpose |
|------------|---------|
| Java | Application development |
| Android Studio | Android development IDE |
| Firebase Firestore | Cloud database |
| Firebase Authentication | Authentication integration |
| ZXing | QR generation and scanning |
| Google ML Kit | Barcode scanning integration |
| Gradle | Build management |
| XML | Android user interface |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Company] --> B[Add Medicine]
    B --> C[Generate QR Code]
    B --> D[(Firebase Firestore)]
    E[Distributor] --> F[Scan QR Code]
    G[Dealer] --> F
    H[User] --> F
    F --> D
    D --> I[Display Medicine Information]
```

---

## 📂 Project Structure

```text
MediScan/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   ├── test/
│   │   └── androidTest/
│   └── build.gradle.kts
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

---

## 📱 Application Workflow

1. Select the appropriate user role.
2. Login or register where applicable.
3. Company adds medicine information.
4. Generate a QR code for the medicine.
5. Scan the QR code using the application.
6. Retrieve medicine information from Firestore.
7. Display the medicine details.

---

## 🚀 Installation

### Prerequisites

- Android Studio
- JDK 11
- Android SDK 35
- Firebase project
- Android device or emulator

### Step 1: Clone the repository

```bash
git clone https://github.com/Yash-SLx/MediScan.git
```

### Step 2: Open in Android Studio

Open the project directory in Android Studio.

### Step 3: Configure Firebase

Connect your own Firebase project and add its
`google-services.json` file inside the `app/` folder.

### Step 4: Build the application

Sync Gradle and run the application on an
Android device or emulator.

---

## 🔮 Future Scope

- [ ] Advanced medicine verification
- [ ] Automated expiry notifications
- [ ] Medicine recall alerts
- [ ] Improved inventory management
- [ ] Multilingual support
- [ ] Enhanced accessibility
- [ ] Improved user experience
- [ ] Clinically reviewed medicine information

---

## ⚠️ Medical Disclaimer

MediScan is an educational software project.
Medicine information is not a substitute for
professional medical advice, diagnosis or treatment.
Always consult a qualified healthcare professional.

---

## 👨‍💻 Project Developer

<div align="center">

### Yash Sonawane

**Computer Science Student | Android Developer**

[![GitHub](https://img.shields.io/badge/GitHub-Yash--SLx-181717?style=for-the-badge&logo=github)](https://github.com/Yash-SLx)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yashsonawane586/)

[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail)](mailto:yashsonawane586@gmail.com)

---

### 💊 MediScan
**Scan • Identify • Inform**

⭐ Star this repository if you find this project interesting!

</div>
