### 🚀 Citizen AI – Smart Public Problem Reporting & Resolution Platform

### 🌍 About the Project

Citizen AI is an AI-powered civic technology platform designed to bridge the gap between citizens and municipal authorities.

The platform enables citizens to report public issues such as potholes, damaged roads, waste management problems, drainage issues, and other civic infrastructure concerns through a digital application.

Municipal administrators can manage complaints, assign tasks to field workers, monitor progress, and track reported issues through an integrated web dashboard.

By combining mobile application development, web technologies, Artificial Intelligence, and location-based services, Citizen AI aims to make civic issue management more accessible, efficient, and transparent.

### 🎯 Project Objectives

* Simplify public problem reporting.

* Improve communication between citizens and municipal authorities.

* Enable efficient complaint assignment and management.

* Track complaint resolution and field worker activities.

* Use AI to assist in civic issue identification and categorization.

* Promote transparency and accountability in civic administration.

### ✨ Key Features

### 📱 1. Citizen Android Application

A mobile application that allows citizens to report and track civic problems.

* Citizen registration and login.

* Report civic issues with photographs.

* Submit complaint location details.

* Track complaint status through a progress timeline.

* View personal complaint history and updates.

* Multilingual support: English, Marathi, and Hindi.

* View individual complaint details and resolution progress.

### 👷 2. Field Worker Application

A dedicated application for municipal field workers to manage assigned tasks.

* Secure worker login.

* View assigned complaints.

* Access complaint details and locations.

* Update task status and work progress.

* Submit work completion reports.

* Monitor assigned field activities.

### 🖥️ 3. Municipal Admin Web Dashboard

A centralized web dashboard for managing civic complaints and field operations.

* Centralized complaint management.

* Assign complaints to relevant departments.

* Allocate tasks to field workers.

* Manage registered citizens and workers.

* Manage municipal departments.

* Monitor complaint statistics.

* Track worker performance.

* View reported complaints through an integrated map.

* Monitor complaint resolution and operational activities.

### 🤖 4. AI-Powered Capabilities

Citizen AI integrates Artificial Intelligence to support smarter civic issue management.

* AI-based complaint image analysis.

* Intelligent complaint categorization.

* AI-assisted priority assessment.

* Google Gemini API integration.

* AI-assisted identification of reported civic problems.

### 🛠️ Technology Stack

| Component                   | Technology                    |
| --------------------------- | ----------------------------- |
| Citizen Android Application | Kotlin                        |
| Field Worker Application    | Kotlin                        |
| Web Admin Dashboard         | React.js                      |
| Backend                     | Python                        |
| Database                    | MongoDB                       |
| AI Integration              | Google Gemini API             |
| API Communication           | REST APIs                     |
| Location Services           | Maps and Location Integration |
| Version Control             | Git & GitHub                  |
| Android Development         | Android Studio                |
| Web Development             | Visual Studio Code            |

### 🏗️ Project Structure

The project is organized into separate directories for the citizen application, field worker application, admin dashboard, and backend services.

```text
Citizen/
│
├── 📁 Citizen web admin/
│   └── Municipal Admin Web Dashboard
│       └── React.js
│
├── 📁 CitizenAI/
│   └── Citizen Android Application
│       └── Kotlin
│
├── 📁 citizen-ai-backend/
│   ├── Python Backend
│   ├── REST API Services
│   ├── Authentication
│   ├── Database Integration
│   └── AI Integration
│
├── 📁 worker/
│   └── Field Worker Android Application
│       └── Kotlin
│
├── 📄 .gitignore
│
├── ⚙️ run-backend.bat
│
├── ⚙️ run-frontend.bat
│
└── 📄 README.md
```

### 📂 Directory Description

1\. Citizen web admin/

Contains the React.js-based municipal administration dashboard for managing complaints, workers, departments, and civic operations.

2\. CitizenAI/

Contains the Kotlin-based Android application through which citizens can register, report civic issues, upload photographs, and track complaints.

3\. citizen-ai-backend/

Contains the Python backend, API services, database integration, authentication, complaint management, and AI-related processing.

4\. worker/

Contains the Kotlin-based field worker application for viewing assigned tasks, updating complaint status, and submitting work completion reports.

5\. .gitignore

Specifies files and directories that should not be tracked by Git.

6\. run-backend.bat

Windows batch script intended to start the backend services.

7\. run-frontend.bat

Windows batch script intended to start the frontend application.

8\. README.md

Contains the project overview, features, technology stack, setup instructions, and documentation.

### 🔄 How the System Works

The Citizen AI platform follows an integrated complaint management workflow:

* Citizen Reporting: Citizens report civic problems by submitting photographs and location details through the Android application.

* Complaint Processing: The backend processes submitted complaints and supports AI-assisted image analysis and categorization.

* Admin Management: Municipal administrators review complaints and assign them to appropriate departments.

* Task Assignment: Administrators allocate complaints to suitable field workers.

* Worker Activities: Field workers receive assigned tasks through the worker application and perform the required work.

* Work Updates: Workers update task progress and submit completion reports.

* Complaint Tracking: Citizens can track their own complaint progress, while administrators monitor overall complaint management activities.

### 👥 User Roles and Responsibilities

| User Role     | Responsibilities                                                                  |
| ------------- | --------------------------------------------------------------------------------- |
| Citizen       | Register, report civic problems, and track personal complaints.                   |
| Field Worker  | View assigned tasks, update work progress, and submit completion reports.         |
| Administrator | Manage complaints, departments, workers, task assignments, and system activities. |

### 🔐 Role-Based Access Control

* Citizens can access and track only their own complaints.

* Administrators can view and manage complaints across the platform.

* Field workers can access their assigned tasks and related information.

* Administrative statistics and overall complaint counts are available to authorized administrators.

### ⚙️ Installation & Setup

### Prerequisites

Make sure the following tools are installed:

* Python

* Node.js and npm

* MongoDB

* Android Studio

* Git

* Google Gemini API Key

### 1\. Clone the Repository

```bash
git clone https://github.com/Saru2248/Citizen.git

cd Citizen
```

### 2\. Backend Setup

Navigate to the backend directory:

```bash
cd citizen-ai-backend
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure the MongoDB connection and required environment variables.

Start the backend using the project's configured startup command.

Alternatively, execute the following script from the project root:

```bash
run-backend.bat
```

### 3\. Web Admin Setup

Navigate to the web admin directory:

```bash
cd "Citizen web admin"
```

Install the frontend dependencies:

```bash
npm install
```

Configure the backend API URL and required environment variables.

Start the development server:

```bash
npm run dev
```

Alternatively, use the following script from the project root:

```bash
run-frontend.bat
```

### 4\. Citizen Android Application Setup

* Open Android Studio.

* Open the `CitizenAI` directory.

* Allow Gradle synchronization to complete.

* Configure the backend API URL.

* Connect an Android device or start an emulator.

* Build and run the application.

### 5\. Field Worker Application Setup

* Open Android Studio.

* Open the `worker` directory.

* Complete Gradle synchronization.

* Configure the backend API URL.

* Connect an Android device or start an emulator.

* Build and run the worker application.

Note: Refer to the individual project configuration files for exact dependency versions, environment variables, and startup commands. The commands above assume standard configurations and should be verified against the actual project files.

Never commit API keys, passwords, database credentials, or other sensitive configuration details to GitHub.

### 🔒 Security Considerations

* Protect API keys and database credentials using environment variables.

* Implement authentication and authorization for backend APIs.

* Restrict citizens to their own complaint records.

* Restrict field workers to their assigned tasks.

* Validate uploaded photographs and API requests.

* Protect sensitive user and location information.

### 🔮 Future Enhancements

* Advanced AI-based civic issue detection.

* Improved complaint prioritization.

* Automated complaint routing.

* Enhanced analytics and reporting.

* Push notifications and real-time updates.

* Integration with additional municipal services.

* Improved AI-powered complaint recommendations.

* Advanced monitoring and performance analytics.

* Duplicate complaint detection.

* AI-assisted complaint verification.

These are proposed enhancements and are not necessarily implemented in the current version.

### 👨‍💻 Project Team

| Name                      | Role        |
| ------------------------- | ----------- |
| Sarthak Vijay Dhumal      | Team Leader |
| Tirthraj Abasaheb Shewale | Team Member |
| Aman Asif Patel           | Team Member |

### 🙏 Special Thanks

We would like to express our heartfelt gratitude to Shraddha Lipane Ma'am, our project guide, for her invaluable guidance, continuous support, encouragement, and constructive feedback throughout the development of Citizen AI.

Her mentorship and suggestions helped us overcome challenges, improve our approach, and make this project a valuable learning experience.

### 🎓 Project Information

| Details        | Description                                                       |
| -------------- | ----------------------------------------------------------------- |
| Project Name   | Citizen AI – Smart Public Problem Reporting & Resolution Platform |
| Project Domain | Artificial Intelligence & Civic Technology                        |
| Project Type   | Academic Team Project                                             |
| Platform       | Android Application & Web Dashboard                               |
| Backend        | Python                                                            |
| Database       | MongoDB                                                           |
| AI Technology  | Google Gemini API                                                 |
| Repository     | GitHub – Citizen AI                                               |

### 💡 Our Vision

To leverage technology and Artificial Intelligence to create smarter, more accessible, and more accountable civic services.

We believe technology is most powerful when it creates meaningful impact on society.

By connecting citizens, municipal authorities, and field workers through an intelligent digital platform, Citizen AI aims to contribute towards smarter cities and better public services.
