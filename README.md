# Telegram Chat App

A modern, secure chat application built with Next.js and Firebase.

## Features

- 🔐 Secure authentication with Firebase Auth
- 💬 Real-time messaging
- 🎨 Modern UI with Tailwind CSS and shadcn/ui components
- 🚀 Built with Next.js 15 and React 19

## Setup Instructions

### Prerequisites

- Node.js (v18 or higher)
- npm or pnpm package manager
- A Firebase project

### Environment Setup

1. Copy the example environment file:
   ```bash
   cp .env.example .env.local
   ```

2. Your `.env.local` file is already configured with the Firebase credentials.

### Installation

1. Install dependencies:
   ```bash
   npm install
   # or
   pnpm install
   ```

2. Run the development server:
   ```bash
   npm run dev
   # or
   pnpm dev
   ```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
telegram-chat-app/
├── app/                    # Next.js app directory
│   ├── chat/              # Chat page
│   ├── signin/            # Sign in page
│   ├── signup/            # Sign up page
│   └── page.tsx           # Landing page
├── components/            # React components
│   ├── ui/               # shadcn/ui components
│   └── sign-in-form.tsx  # Sign in form component
├── hooks/                # Custom React hooks
├── lib/                  # Utility functions
└── styles/               # Global styles
```

## Firebase Configuration

The app uses the following Firebase services:

- **Authentication**: Email/password authentication
- **Realtime Database**: For storing chat messages
- **Storage**: For file uploads
- **Analytics**: For tracking app usage

All Firebase configuration is stored in environment variables for security.

## Environment Variables

The following environment variables are required:

- `NEXT_PUBLIC_FIREBASE_API_KEY`
- `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `NEXT_PUBLIC_FIREBASE_DATABASE_URL`
- `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
- `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`
- `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
- `NEXT_PUBLIC_FIREBASE_APP_ID`
- `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Security Notes

- Never commit `.env.local` or any file containing Firebase credentials to version control
- The `.gitignore` file is configured to exclude environment files
- Use Firebase security rules to protect your data
- Enable Firebase App Check for additional security

## License

This project is private and not licensed for public use.
