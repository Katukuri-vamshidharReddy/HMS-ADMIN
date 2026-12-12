# 🏨 HMS Admin – Hostel Management System

An Android application built for hostel administrators to manage essential hostel operations, including room management, bed allocation, student records, and attendance tracking through a remote REST API.

## 📌 Overview

HMS Admin provides administrators with a mobile interface for managing day-to-day hostel activities. It communicates with a backend server to perform data operations and provides dedicated modules for managing rooms, beds, students, and attendance.

## ✨ Features

### 🔐 Admin Authentication
- Administrator login.
- Session persistence using SharedPreferences.

### 📊 Dashboard
- Centralized home screen.
- Navigation to the main hostel management modules.

### 🏠 Room Management
- Add new rooms with room types such as General and Bedroom.
- View existing rooms.
- Update and delete room details.

### 🛏️ Bed Management
- Add beds to rooms of type Bedroom.
- View and manage individual beds.
- Update or remove bed records.

### 👨‍🎓 Student Management
- Register new students.
- Assign students to available rooms and beds.
- View and update student information.
- Delete student records.
- Remove room assignments.

### 📅 Attendance Tracking
- View student attendance records.
- Select attendance dates.
- Filter records by date, room number, or student name.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Java | Android application development |
| Android | Mobile application platform |
| Gradle | Build and dependency management |
| REST API | Backend communication |
| HttpURLConnection | HTTP requests |
| JSON | Data exchange |
| AsyncTask | Asynchronous network operations |
| SharedPreferences | Session persistence |
| RecyclerView | Displaying lists |
| CardView | UI card layouts |
| Spinner | Selection controls |
| FloatingActionButton | Quick actions |

## 🏗️ Application Architecture

The application follows a client-server architecture.

1. The administrator interacts with the Android application.
2. The application sends HTTP POST requests to the backend REST API.
3. The backend processes data operations.
4. JSON responses are returned to the application.
5. The application updates the interface with the received data.

Network operations are handled asynchronously using `AsyncTask`.

## 📂 Project Structure

```text
app/src/main/java/com/example/hmsadmin/
│
├── Activities/
│   ├── LoginActivity
│   ├── HomeActivity
│   └── MainActivity
│
├── Adapters/
│   ├── AllRoomAdapter
│   └── StudentAdapter
│
├── Models/
│   ├── AllRooms
│   ├── Students
│   └── Beds
│
├── RestAPI.java
└── JSONParse.java
```

*Note: This is a simplified representation of the main project packages and files.*

## ⚙️ Setup and Installation

### Prerequisites
- Android Studio
- Java Development Kit (JDK)
- Android SDK
- Internet connectivity
- Access to the configured backend service

### 1. Clone the Repository

```bash
git clone https://github.com/Katukuri-vamshidharReddy/HMS-ADMIN.git
```

### 2. Open in Android Studio

- Launch Android Studio.
- Select **Open an Existing Project**.
- Navigate to the cloned repository.

### 3. Sync Gradle

Allow Android Studio to synchronize Gradle and download the required dependencies.

### 4. Backend Configuration

The application is configured to communicate with the following backend endpoint:

```text
http://ahostel.hostoise.com/Handler1.ashx
```

The endpoint is referenced in:

```text
app/src/main/java/com/example/hmsadmin/RestAPI.java
```

The backend service must be accessible for the application's data operations to work.

### 5. Build and Run

- Build the project in Android Studio.
- Select an Android emulator or connected physical device.
- Run the application.

## 🔒 Security Considerations

The existing application communicates with its backend using HTTP. HTTP does not encrypt network traffic. HTTPS should be used in a production deployment to protect credentials and application data.

## 🚀 Future Improvements

- Migrate network operations to modern Android networking APIs.
- Improve API error handling and loading states.
- Introduce HTTPS-based backend communication.
- Improve UI responsiveness and accessibility.
- Add automated application tests.

## 👨‍💻 Author

**Vamshidhar Reddy Katukuri**

Computer Science Graduate | M.Sc. Web Engineering Student at TU Chemnitz

🔗 [GitHub Profile](https://github.com/Katukuri-vamshidharReddy)

---

If you find this project interesting, feel free to explore the repository!
