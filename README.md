# 📈 Stocks App

A modern stock market dashboard built with **Next.js, React, TypeScript and Tailwind CSS**.

The application allows users to monitor stocks, explore company information and create personalized price alerts. It also demonstrates a full-stack architecture integrating authentication, MongoDB persistence, background jobs and email notifications.

## 🚀 Live Demo

[Open the application](https://stocks-app-wheat.vercel.app/)

## ✨ Features

- 📊 Stock market dashboard
- 🔎 Stock search and company information
- 📈 Interactive market charts with TradingView
- 🔔 Personalized stock price alerts
- 📧 Email notifications
- 🔐 User authentication
- 💾 MongoDB persistence
- ⚡ Background processing with Inngest
- 📱 Responsive interface
- 🧩 Reusable UI components

## 🛠️ Tech Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- React Hook Form

### Backend & Data

- Next.js server-side capabilities
- MongoDB
- Better Auth
- Inngest

### Integrations

- TradingView Widgets
- Nodemailer

### Development & Deployment

- Docker
- Docker Compose
- Vercel
- ESLint
- GitHub Actions

## 🏗️ Architecture

The application uses a modular full-stack architecture based on Next.js.

```text
User
 │
 ▼
Next.js Application
 │
 ├── Authentication ──────► Better Auth
 │
 ├── Stock Data
 │
 ├── User Preferences
 │
 └── Stock Alerts
          │
          ▼
       Inngest
          │
          ▼
    Alert Processing
          │
          ▼
      Nodemailer
          │
          ▼
    Email Notification
```

Background processing is separated from the user-facing request lifecycle, allowing alert-related operations to run independently.

## 📁 Project Structure

```text
stocks-app/
├── app/                  # Next.js application routes and features
├── components/           # Reusable UI components
├── database/             # Database-related logic
├── docs/                 # Technical documentation
├── hooks/                # Reusable React hooks
├── lib/                  # Shared utilities and application services
├── middleware/           # Request middleware
├── public/               # Static assets
├── scripts/              # Development/application scripts
├── types/                # Shared TypeScript types
├── .github/
│   └── workflows/        # GitHub Actions workflows
├── Dockerfile
├── docker-compose.yml
└── ...
```

## 🔐 Authentication

Authentication is implemented with **Better Auth**.

Authenticated users can access user-specific functionality such as personalized stock alerts and preferences.

## 🔔 Stock Alerts

Users can configure alerts for stocks they want to monitor.

The alert workflow is designed to use **Inngest** for background processing. When an alert condition is processed, **Nodemailer** can be used to send the corresponding email notification.

## 💾 Database

**MongoDB** is used as the persistent data store for application and user-related information.

## 🐳 Docker

The repository includes Docker configurations for running the application in containerized environments.

Example:

```bash
docker compose up
```

Production configuration:

```bash
docker compose -f docker-compose.prod.yml up
```

## ⚙️ Getting Started

### Prerequisites

Make sure you have:

- Node.js
- npm
- MongoDB
- Docker (optional)

### Clone the repository

```bash
git clone https://github.com/atelesjr/stocks-app.git
cd stocks-app
```

### Install dependencies

```bash
npm install
```

### Configure environment variables

Create a `.env.local` file based on the variables required by the application.

```bash
cp .env.example .env.local
```

Configure the required services, such as MongoDB, authentication, email, market data and Inngest.

> Do not commit API keys, credentials or other sensitive information to the repository.

### Run the development server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:3000
```

## 🧪 Code Quality

Run ESLint:

```bash
npm run lint
```

## 🚀 Deployment

The application is deployed using **Vercel**.

Production URL:

https://stocks-app-wheat.vercel.app/

The repository also contains Docker configuration, making it possible to adapt the application to other deployment environments.

## 🎯 Technical Concepts Demonstrated

This project demonstrates practical experience with:

- Next.js App Router
- React and TypeScript
- Server/client boundaries
- Authentication
- MongoDB
- Event-driven architecture
- Background jobs
- Email notifications
- Form management
- Responsive UI
- Component-based architecture
- Tailwind CSS
- shadcn/ui
- Docker
- Docker Compose
- Vercel
- GitHub Actions
- Third-party API integrations

## 👨‍💻 Author

**Agostinho Teles Jr.**

Senior Front-End Developer specializing in **React.js, Next.js and TypeScript**, with extensive experience building modern web applications and front-end architectures.

- GitHub: [@atelesjr](https://github.com/atelesjr)
- LinkedIn: [linkedin.com/in/atelesjr](https://linkedin.com/in/atelesjr)

---

⭐ Feel free to explore the repository and the application architecture.
