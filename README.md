# 🚀 EXULT 2.0 – Smartphone Maniacs

> The ultimate smartphone knowledge quiz competition platform by **IEDC CEK**

![EXULT 2.0](https://img.shields.io/badge/EXULT-2.0-00f0ff?style=for-the-badge&labelColor=030014)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Firebase Setup](#-firebase-setup)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Running Locally](#-running-locally)
- [Admin Setup](#-admin-setup)
- [Deployment](#-deployment)
- [API Documentation](#-api-documentation)
- [CSV/Excel Format](#-csvexcel-format-for-bulk-upload)

---

## ✨ Features

### User Features
- 🏠 **Landing Page** – EXULT 2.0 branding, rules, prizes, countdown timer
- 📝 **Registration & Login** – Firebase Authentication with email/password
- 📊 **Dashboard** – Quiz status, settings, and start button
- 🎯 **Quiz Engine** – MCQ with timer, navigation, progress tracking
- 🔒 **Anti-Cheating System** – Fullscreen enforcement, tab switch detection, auto-submit
- ☝️ **One Attempt Policy** – Server-enforced single attempt per user
- 📈 **Results** – Score, percentage, animated display
- 🏆 **Leaderboard** – Public rankings (Top 10/50/100)

### Admin Features
- 📊 **Dashboard** – Total participants, attempts, average/highest scores
- ❓ **Question Management** – CRUD + bulk CSV/Excel upload
- ⚙️ **Quiz Control** – Configure start/end times, duration, randomization
- 👥 **Participant Management** – Search, filter, violation tracking
- 📥 **Export** – Download results as CSV or Excel

### Design
- 🌌 Dark futuristic space theme with animated particles
- 💎 Glassmorphism cards with neon cyan/blue effects
- 🎮 Pixel gaming-style headings (Press Start 2P font)
- 📱 Fully responsive for mobile and desktop
- ✨ Smooth animations with Framer Motion

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Tailwind CSS v4, Framer Motion |
| Backend | Node.js, Express.js |
| Database | Firebase Firestore |
| Auth | Firebase Authentication |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |

---

## 📁 Project Structure

```
quiz/
├── client/                    # React frontend
│   ├── src/
│   │   ├── components/        # UI components
│   │   │   ├── layout/        # Navbar, Footer, ParticleBackground
│   │   │   └── landing/       # Hero, Rules, Prizes, Countdown
│   │   ├── pages/             # Route pages
│   │   ├── context/           # Auth context
│   │   ├── hooks/             # Custom hooks (timer, anti-cheat)
│   │   ├── services/          # API layer (axios + Firebase)
│   │   └── index.css          # Global styles & design system
│   ├── vercel.json
│   └── package.json
│
├── server/                    # Express backend
│   ├── src/
│   │   ├── config/            # Firebase Admin SDK
│   │   ├── middleware/        # Auth & admin middleware
│   │   ├── routes/            # API route handlers
│   │   └── utils/             # Admin seed script
│   ├── render.yaml
│   └── package.json
│
└── README.md
```

---

## 📋 Prerequisites

- Node.js 18+ installed
- Firebase project with Firestore & Authentication enabled
- npm or yarn

---

## 🔥 Firebase Setup

### 1. Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **Add Project** → name it (e.g., `exult2-quiz`)
3. Disable Google Analytics (optional)

### 2. Enable Authentication
1. Go to **Authentication** → **Sign-in method**
2. Enable **Email/Password** provider

### 3. Create Firestore Database
1. Go to **Firestore Database** → **Create database**
2. Start in **production mode**
3. Choose your preferred region

### 4. Set Firestore Rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read their own profile
    match /users/{userId} {
      allow read: if request.auth != null && request.auth.uid == userId;
      allow write: if false; // Server-only writes
    }
    
    // Quiz settings readable by all authenticated users
    match /quizSettings/{doc} {
      allow read: if true;
      allow write: if false;
    }
    
    // Results readable only by owner
    match /results/{userId} {
      allow read: if request.auth != null && request.auth.uid == userId;
      allow write: if false;
    }
    
    // Leaderboard (results) readable by all
    match /results/{doc} {
      allow read: if true;
    }
    
    // Everything else: server-only
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

### 5. Get Client Config
1. Go to **Project Settings** → **General** → **Your apps**
2. Click **Web** (</>), register the app
3. Copy the `firebaseConfig` object values

### 6. Get Service Account Key
1. Go to **Project Settings** → **Service accounts**
2. Click **Generate new private key**
3. Save the JSON file securely
4. You'll need: `project_id`, `client_email`, `private_key`

---

## 🚀 Installation

```bash
# Clone the repo
git clone <your-repo-url>
cd quiz

# Install client dependencies
cd client
npm install

# Install server dependencies
cd ../server
npm install
```

---

## 🔐 Environment Variables

### Client (`client/.env`)
```env
VITE_API_URL=http://localhost:5000/api
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
VITE_FIREBASE_APP_ID=your-app-id
```

### Server (`server/.env`)
```env
PORT=5000
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=your-service-account-email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_KEY\n-----END PRIVATE KEY-----\n"
CORS_ORIGIN=http://localhost:5173
```

---

## 🏃 Running Locally

```bash
# Terminal 1: Start backend
cd server
npm run dev

# Terminal 2: Start frontend
cd client
npm run dev
```

Frontend: http://localhost:5173
Backend: http://localhost:5000

---

## 👑 Admin Setup

1. **Register** a normal account through the app
2. **Run the seed script** to promote to admin:

```bash
cd server
node src/utils/seedAdmin.js admin@example.com
```

3. **Login** with that account and access `/admin/dashboard`

---

## 🌐 Deployment

### Frontend → Vercel

1. Push code to GitHub
2. Go to [vercel.com](https://vercel.com) → Import project
3. Set root directory to `client`
4. Build command: `npm run build`
5. Output directory: `dist`
6. Add environment variables (all `VITE_*` variables)

### Backend → Render

1. Go to [render.com](https://render.com) → New Web Service
2. Connect your repo
3. Set root directory to `server`
4. Build command: `npm install`
5. Start command: `npm start`
6. Add environment variables (PORT, FIREBASE_*, CORS_ORIGIN)
7. Set CORS_ORIGIN to your Vercel frontend URL

---

## 📡 API Documentation

### Auth Routes (`/api/auth`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/register` | ✅ | Create user profile |
| GET | `/me` | ✅ | Get user profile |
| POST | `/forgot-password` | ❌ | Password reset |

### Quiz Routes (`/api/quiz`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/settings` | ❌ | Get quiz settings |
| GET | `/questions` | ✅ | Get quiz questions |
| POST | `/save-progress` | ✅ | Auto-save answers |
| POST | `/submit` | ✅ | Submit quiz |
| GET | `/result` | ✅ | Get user result |

### Leaderboard (`/api/leaderboard`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | ❌ | Get leaderboard (?limit=10) |

### Admin Routes (`/api/admin`) — All require admin auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/dashboard` | Dashboard stats |
| GET/POST | `/questions` | List/Add questions |
| PUT/DELETE | `/questions/:id` | Update/Delete question |
| POST | `/questions/bulk` | Bulk upload (CSV/Excel) |
| GET/PUT | `/quiz-settings` | Get/Update quiz settings |
| POST | `/quiz/open` | Activate quiz |
| POST | `/quiz/close` | Deactivate quiz |
| GET | `/participants` | List participants |
| GET | `/export/csv` | Export as CSV |
| GET | `/export/excel` | Export as Excel |

---

## 📄 CSV/Excel Format for Bulk Upload

Your file should have these columns:

| Question | Option A | Option B | Option C | Option D | Correct Answer |
|----------|----------|----------|----------|----------|----------------|
| What is...? | Choice 1 | Choice 2 | Choice 3 | Choice 4 | A |

Column names are flexible: `Question`, `question`, `Option A`, `optionA`, etc.

---

## 📄 License

This project is built for IEDC CEK's EXULT 2.0 event.

---

Built with ❤️ by **IEDC CEK**
