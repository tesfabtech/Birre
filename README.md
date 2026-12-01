
# Birre 💚

### Personal Expense Tracking Made Simple

Birre is a personal finance and expense-tracking mobile application designed to help people manage their money, track daily expenses, monitor spending habits, and gain better control over their finances.

Built with React Native and Expo, Birre provides a simple and accessible way to record expenses and understand where money goes.

---

## 📱 About the Project

Managing personal finances can be challenging, especially when daily expenses are not properly recorded or monitored.

Birre aims to solve this problem by providing a convenient platform where users can record their transactions, organize expenses, and keep track of their financial activities.

The project is currently in its **Version 1 testing phase**, with future improvements planned based on user feedback.

---

## ✨ Features

- **Google Authentication** – Secure account registration and sign-in using Google.
- **Expense Tracking** – Record and manage personal expenses.
- **Transaction Management** – Keep track of financial activities.
- **Personal Accounts** – Each user has their own account and data.
- **Mobile Experience** – A clean and accessible mobile interface.
- **Cloud Backend** – Backend services and database hosted online.

---

## 🛠️ Tech Stack

### Mobile Application
- React Native
- Expo
- TypeScript
- Expo Router
- Firebase Authentication

### Backend
- Node.js
- Express.js
- TypeScript
- Prisma ORM

### Database
- PostgreSQL
- Supabase

### Deployment & Development
- Git and GitHub
- Render (Backend Hosting)
- Expo Application Services (EAS)

---

## 🏗️ Project Architecture

Birre follows a client-server architecture.

```text
           ┌──────────────────────┐
           │    Birre Mobile     │
           │ React Native / Expo │
           └──────────┬───────────┘
                      │
                      │ API Requests
                      │ Firebase ID Token
                      ▼
           ┌──────────────────────┐
           │     Birre API       │
           │   Node.js / Express │
           └──────────┬───────────┘
                      │
                      │ Prisma ORM
                      ▼
           ┌──────────────────────┐
           │   PostgreSQL DB     │
           │      Supabase       │
           └──────────────────────┘
```

Firebase Authentication handles user identity, while the Birre backend manages application data and database operations.

---

## 📂 Project Structure

```text
birre/
│
├── mobile/                 # React Native mobile application
│   ├── src/
│   │   ├── app/            # Application screens and navigation
│   │   ├── components/     # Reusable UI components
│   │   ├── context/        # Application contexts
│   │   └── ...
│   ├── assets/             # Images and application assets
│   ├── app.json            # Expo configuration
│   ├── eas.json            # EAS build configuration
│   └── package.json
│
├── backend/                # Node.js backend API
│   ├── prisma/             # Database schema and migrations
│   ├── src/                # Backend source code
│   ├── prisma7.config.ts
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started

Follow these instructions to run Birre locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git
- Expo CLI / EAS CLI
- PostgreSQL or a Supabase database

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/birre.git
```

```bash
cd birre
```

### 2. Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory.

Configure the required environment variables:

```env
DATABASE_URL=your_database_connection_string
DIRECT_URL=your_direct_database_connection_string
FIREBASE_SERVICE_ACCOUNT=your_firebase_service_account
```

Generate the Prisma client:

```bash
npx prisma generate
```

Run database migrations:

```bash
npx prisma migrate deploy
```

Start the backend:

```bash
npm run start
```

### 3. Set Up the Mobile Application

Open another terminal:

```bash
cd mobile
npm install
```

Create a `.env` file and configure:

```env
EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID=your_google_web_client_id
```

Start the Expo development server:

```bash
npx expo start
```

Follow the Expo instructions to run the application on a supported device or emulator.

**Note:** Firebase configuration, Google OAuth credentials, backend environment variables, and other required project settings must be configured before the application can run correctly.

---

## 📦 Android APK

Birre supports Android APK builds through Expo Application Services (EAS).

To create a preview APK:

```bash
eas build --platform android --profile preview
```

The resulting APK can be installed directly on compatible Android devices.

---

## 🔐 Security

Birre uses Firebase Authentication to authenticate users and a backend API to manage application data.

- Authentication tokens are used for protected API requests.
- Database access is managed through the backend.
- Sensitive credentials and environment files must never be committed to GitHub.
- Each user's data should only be accessible to that authenticated user.

---

## 🗺️ Roadmap

Birre is an evolving project. Planned improvements include:

- [ ] Enhanced expense analytics and visual reports
- [ ] Monthly and weekly spending summaries
- [ ] Budget planning and management
- [ ] Improved transaction categorization
- [ ] Search and filtering improvements
- [ ] Better user experience and interface refinements
- [ ] Additional financial management tools

Features will be prioritized based on testing, feedback, and development progress.

---

## 🧪 Current Status

**Version:** 1.0.0 (Testing)

**Platform:** Android

**Status:** Initial release – Developer testing

Birre is currently being tested with a small group of users and developers. Feedback and bug reports are welcome.

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Open a Pull Request.

Please describe your changes clearly when submitting contributions.

---

## 📩 Feedback & Support

Found a bug or have an idea to improve Birre?

Feel free to open an issue in this repository.

Your feedback helps make Birre better.

---

## 👨‍💻 Author

**Tesfab Tefera**

Developer and creator of Birre.

---

<p align="center">
  Made with 💚 for better financial management.
</p>
