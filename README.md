# EduPrerna 🎓

> Empowering rural education through accessible, engaging, and inclusive digital learning.

EduPrerna is a digital learning platform developed for **Smart India Hackathon 2025** under the **Smart Education** theme. The project focuses on making quality digital learning more accessible to rural school students by addressing challenges such as unreliable internet connectivity, language barriers, limited access to engaging learning resources, and the need for better student progress tracking.

The platform combines **offline-first learning, gamification, multilingual support, progress tracking, and teacher-focused insights** to create an accessible learning experience for students.

---

## 🏆 Smart India Hackathon 2025

| Details | Information |
|---|---|
| **Problem Statement ID** | 25019 |
| **Problem Statement** | Digital Learning Platform for Rural School Students in Nabha |
| **Theme** | Smart Education |
| **Category** | Software |
| **Team Name** | NERD NETWORKS |
| **Team ID** | 77339 |

---

## 🎯 Problem

Students in rural areas may face challenges such as:

- 🌐 Limited or unreliable internet connectivity
- 📱 Limited access to high-end devices
- 🗣️ Language barriers in digital learning
- 📚 Lack of engaging and interactive STEM learning resources
- 👨‍🏫 Limited visibility into student learning progress

EduPrerna aims to address these challenges through a lightweight and accessible digital learning platform.

---

# ✨ Key Features

## 📴 Offline-First Learning

EduPrerna is designed with an offline-first approach to support learning in areas with limited internet connectivity.

The application uses technologies such as:

- Progressive Web App (PWA) capabilities
- IndexedDB for local data storage
- Local caching and synchronization support

This enables learning experiences to continue even when a stable internet connection is unavailable.

---

## 🎮 Gamified Learning

EduPrerna incorporates gamification to make learning more engaging and interactive.

The platform supports concepts such as:

- Points
- Badges
- Levels
- Interactive quizzes
- Challenges
- Learning activities
- Interactive mini-games

Technologies such as **Phaser.js** and **Lottie animations** are used to support interactive and engaging learning experiences.

---

## 🌐 Multilingual Learning

The application supports multilingual learning using:

- `i18next`
- `react-i18next`

The EduPrerna proposal focuses on supporting:

- English
- Hindi
- Punjabi

This helps make learning content more inclusive and accessible.

---

## 📊 Learning Analytics and Progress Tracking

EduPrerna includes functionality for tracking and visualizing learning progress.

The application uses:

- Chart.js
- React Chart.js
- Redux Toolkit

These technologies support the management and visualization of learning-related data and progress.

---

## 👨‍🏫 Teacher Support

EduPrerna is designed to support educators by providing visibility into student learning and progress.

The proposed teacher-focused functionality includes:

- Student progress tracking
- Performance insights
- Learning analytics
- Identification of learning gaps

---

## 📄 Report and Data Export

The project includes support for generating and exporting data using:

- jsPDF
- jsPDF AutoTable
- XLSX
- FileSaver

These libraries enable features related to PDF and spreadsheet-based exports.

---

## 🔍 Search Functionality

The project uses **Fuse.js** to support efficient and flexible search functionality within application data.

---

# 🛠️ Tech Stack

## Frontend

- React 19
- TypeScript
- Vite
- React Router DOM

## State Management

- Redux Toolkit
- React Redux
- React Context

## Styling

- Tailwind CSS
- PostCSS
- Autoprefixer

## Backend and Cloud Services

- Firebase

Firebase can be used for services such as:

- Authentication
- Cloud data storage
- Data synchronization

---

## Offline Storage

- IndexedDB
- `idb`

---

## Internationalization

- i18next
- react-i18next

---

## Gamification and Interactive Learning

- Phaser.js
- Lottie React

---

## Data Visualization

- Chart.js
- react-chartjs-2

---

## Search

- Fuse.js

---

## Data Export

- jsPDF
- jsPDF AutoTable
- XLSX
- FileSaver

---

## Progressive Web App

- vite-plugin-pwa

---

# 📂 Project Structure

```text
EduPrerna/
│
├── public/
│   └── vite.svg
│
├── src/
│   │
│   ├── assets/
│   │   └── Images, icons, and static assets
│   │
│   ├── components/
│   │   └── Reusable UI components
│   │
│   ├── contexts/
│   │   └── React Context providers
│   │
│   ├── data/
│   │   └── Application and learning data
│   │
│   ├── firebase/
│   │   └── Firebase configuration and integration
│   │
│   ├── hooks/
│   │   └── Custom React hooks
│   │
│   ├── pages/
│   │   └── Application pages and screens
│   │
│   ├── services/
│   │   └── Application services and business logic
│   │
│   ├── store/
│   │   └── Redux store and state management
│   │
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   ├── sw-update.tsx
│   └── vite-env.d.ts
│
├── .env
├── .gitignore
├── README.md
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.app.json

⚙️ Getting Started
Prerequisites

Before running the project, ensure that the following are installed:

Node.js
npm

Verify the installation:

node --version
npm --version
Installation

Clone the repository:

git clone <repository-url>

Navigate to the project directory:

cd eduprerna

Install the required dependencies:

npm install
Run the Development Server

Start the application using:

npm run dev

Vite will provide a local development URL.

📜 Available Scripts
Start Development Server
npm run dev

Runs the application using the Vite development server.

Build for Production
npm run build

Performs TypeScript compilation and generates an optimized production build.

Run ESLint
npm run lint

Checks the project for linting issues.

Preview Production Build
npm run preview

Runs a local preview of the production build.

🔐 Authentication

EduPrerna supports authentication functionality with Firebase integration.

The project can also be configured for demo authentication depending on the environment configuration.

Example environment configuration:

VITE_AUTH_DEMO=true

For Firebase-based authentication, configure the required Firebase environment variables in the local environment configuration.

⚠️ Never commit sensitive Firebase credentials or private environment variables to a public repository.

📴 Offline-First Approach

A major objective of EduPrerna is supporting students in regions with unreliable connectivity.

The platform architecture includes:

Learning content and application data can be cached locally.
Student progress can be stored using browser storage technologies.
The application can continue functioning during periods of limited connectivity.
Cloud synchronization can occur when connectivity becomes available.

This approach supports the project's goal of improving access to digital learning in rural environments.

🎓 Educational Impact

EduPrerna aims to contribute to:

📚 Improved Learning Engagement

Gamified activities can make learning more interactive and engaging.

🔬 Improved STEM Learning

Interactive learning activities can help students engage with STEM subjects more effectively.

🌉 Bridging the Digital Divide

Offline-first functionality helps support students with limited internet access.

👨‍🏫 Empowering Educators

Learning insights and progress tracking can assist teachers in monitoring student development.

🤝 Collaborative Learning

The broader EduPrerna concept encourages peer learning, collaboration, and knowledge sharing.

🚀 Future Scope

Potential future enhancements include:

🤖 AI-powered personalized learning paths
🧠 Adaptive learning based on student performance
🎙️ Voice-based learning assistance
📈 Advanced learning analytics
👨‍👩‍👧 Parent dashboards
🤝 Peer learning communities
🏆 Expanded gamification features
📴 Improved offline synchronization
📚 Additional subjects and learning modules
👥 Team
NERD NETWORKS

Developed for Smart India Hackathon 2025.

Team ID: 77339

📚 Project Reference

Smart India Hackathon 2025

Problem Statement ID: 25019
Digital Learning Platform for Rural School Students in Nabha

📄 License

This project was developed for educational, innovation, and Smart India Hackathon purposes.

License information can be added here if the project is released under an open-source license.

<div align="center">
EduPrerna

Empowering Rural Education Through Accessible Digital Learning

</div> ```
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
