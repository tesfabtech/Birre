# Birre 💚

**A personal finance mobile app for managing income, budgets, expenses, savings, and everyday money decisions.**

Birre helps users understand where their money comes from, how it is allocated, and where it goes. It uses a bucket-based budgeting approach to organize money into categories such as essentials, emergency savings, investments, and flexible spending.

> **Project status:** V1 is under active development. The implemented workflows have been manually tested by the developer on Android. This repository does not represent a claim of a public production release or an established user base.

---

## Overview

Managing money is not only about recording expenses. It also means understanding income sources, planning how available money should be allocated, tracking spending against those allocations, and making progress toward savings goals.

Birre brings these activities together in one mobile application. Users can manage income sources, organize money into buckets, record expenses, transfer money between buckets, and monitor savings goals.

## Features

### Authentication and account
- Firebase Authentication with Google Sign-In.
- Authenticated API requests using Firebase ID tokens.
- User profile retrieval and account deletion.
- Local authentication-state persistence.

### Money sources and financial periods
- Manage regular and occasional income sources.
- Configure source details such as expected amount, frequency, and next expected date.
- Activate or deactivate income sources.
- Organize financial activity into financial periods.

### Income and allocation
- Record, edit, and delete income transactions.
- Associate income with its source.
- Allocate income using percentage-based allocation plans and rules.
- Review how income is distributed across buckets.

### Buckets and expenses
- Organize money into buckets:
  - Essentials
  - Emergency
  - Investment
  - Flexible
  - Buffer
  - Unallocated
  - Custom buckets
- View bucket balances and manage bucket status.
- Record and manage expenses, including category, notes, and need/want classification.
- Manage expense categories.

### Transfers and transaction history
- Transfer money between buckets.
- Review income, expenses, and transfers in a combined transaction history.
- Edit or delete supported transaction records.

### Savings goals and dashboard
- Create savings goals with target amounts and dates.
- Track progress toward each goal.
- View financial balances and dashboard information.
- Toggle visibility of sensitive balance information.

### Data management
- Restore supported deleted records from trash.
- Scheduled cleanup of eligible trashed records.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Mobile application | React Native, Expo, TypeScript, Expo Router |
| Authentication | Firebase Authentication, Firebase Admin SDK |
| Backend API | Node.js, Express 5, TypeScript |
| Database | PostgreSQL, hosted with Supabase |
| ORM and database access | Prisma 7, PostgreSQL adapter |
| Background jobs | node-cron |
| Local persistence | AsyncStorage |
| Development | Git, GitHub, npm |

---

## Architecture

Birre uses a client-server architecture. The mobile application communicates with the Express API. Firebase handles authentication, and the backend verifies Firebase ID tokens before handling protected requests. Prisma is used for database access.

```text
┌─────────────────────────────┐
│       Birre Mobile          │
│   React Native / Expo       │
└──────────────┬──────────────┘
               │ HTTPS API requests
               │ Firebase ID token
               ▼
┌─────────────────────────────┐
│        Birre API            │
│      Node.js / Express      │
│   Firebase Admin SDK        │
└──────────────┬──────────────┘
               │ Prisma
               ▼
┌─────────────────────────────┐
│        PostgreSQL           │
│      Supabase-hosted        │
└─────────────────────────────┘

Firebase Authentication
        │
        └── User authentication and identity
```

---

## Repository Structure

```text
Birre/
├── mobile/
│   ├── src/
│   │   └── app/              # Expo Router screens and routes
│   ├── assets/
│   ├── app.json
│   └── package.json
│
├── backend/
│   ├── prisma/
│   │   └── schema.prisma     # Database schema
│   ├── src/                  # Express API source code
│   ├── prisma7.config.ts
│   └── package.json
│
└── README.md
```

---

## Getting Started

These instructions outline the local setup. You will need to provide your own Firebase and database credentials; secrets are not included in this repository.

### Prerequisites

- Node.js and npm
- Git
- A PostgreSQL database (or a Supabase PostgreSQL project)
- A Firebase project configured for the authentication methods used by the app
- Android device or emulator for running the mobile application

### 1. Clone the repository

```bash
git clone https://github.com/tesfabtech/Birre.git
cd Birre
```

### 2. Configure and run the backend

```bash
cd backend
npm install
```

Create the backend environment file and provide the database connection details and Firebase Admin credentials required by the backend.

Example placeholders:

```env
DATABASE_URL=your_database_connection_string
DIRECT_URL=your_direct_database_connection_string
FIREBASE_SERVICE_ACCOUNT=your_firebase_service_account_configuration
```

Use the variable names and credential format expected by the current backend configuration. Do not commit real credentials.

Generate the Prisma client:

```bash
npx prisma generate
```

Apply database migrations using the migration workflow configured for this project and your target database. For a database that already has the project's migrations, the deployment command is:

```bash
npx prisma migrate deploy
```

Start the backend using the development or start script defined in `backend/package.json`.

### 3. Configure and run the mobile application

Open another terminal:

```bash
cd mobile
npm install
```

Configure the Firebase/Google Sign-In settings and the public environment variables required by the mobile app. For example, the Google web client ID is configured using:

```env
EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID=your_google_web_client_id
```

Also configure the API base URL for your local backend using the environment variable expected by the mobile application.

Start the Expo development server:

```bash
npx expo start
```

Use the Expo instructions to open the app on an Android device or emulator. Ensure the device can reach your backend API; a device cannot normally reach a computer's localhost address directly.

> The exact environment variables, Firebase configuration files, and script names are defined by the current source code and package configuration. Configure those values before running the application.

---

## Security Notes

- Firebase Authentication is used to establish user identity.
- The backend verifies Firebase ID tokens for protected API operations.
- Database operations are performed through the backend API.
- Keep database credentials, Firebase service-account credentials, and other secrets out of source control.
- Ensure user-owned records are accessed only by the authenticated owner.

---

## Project Scope and Future Work

Birre is being developed iteratively. The features listed above describe the current implemented scope. Further improvements may include deeper financial insights, richer reporting, and refinements to the budgeting experience. These should be treated as future work unless they are implemented in the application.

---

## Contributing

This is an actively developed project. Suggestions and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request with a clear description.

For bugs or feature suggestions, open an issue in this repository.

---

## Author

**Tesfab Tefera**

- GitHub: [@tesfabtech](https://github.com/tesfabtech)

---

<p align="center">
  Made with 💚 for more intentional money management.
</p>
