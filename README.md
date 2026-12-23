# AI Mock Interview

An AI-powered placement training platform for practicing interviews, analyzing responses, improving resumes, and tracking preparation progress.

## Features

- **Mock interviews** - Practice aptitude, HR, and technical interview questions
- **AI-generated questions** - Get role-specific questions tailored to a candidate's resume and target job
- **Voice and text answers** - Submit answers by typing or with speech recording
- **Interview analysis** - Review communication, technical skills, confidence, body language, and speech
- **Resume analyzer** - Receive AI-powered resume feedback and improvement suggestions
- **Personalized learning** - Generate study plans and vocabulary-building exercises
- **Peer practice** - Practice in real-time with other users
- **Company simulator** - Prepare for role-specific and company-specific interview scenarios
- **Dashboard and leaderboard** - Track performance and compare progress

## Tech Stack

- Next.js 15 with the App Router
- React 18 and TypeScript
- Tailwind CSS
- NextAuth.js
- MongoDB with Mongoose
- Google Genkit and Gemini AI
- Cloudinary
- WebRTC for peer practice
- Radix UI and Lucide icons

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A MongoDB database
- API credentials for the integrations you plan to use

### Installation

```bash
npm install
```

Create a `.env.local` file in the project root:

```env
# Database
MONGODB_URI=mongodb://localhost:27017/ai-mock-interview

# Authentication
NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=http://localhost:9002
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# AI
GEMINI_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_api_key

# Speech services
ASSEMBLYAI_API_KEY=your_assemblyai_api_key
DEEPGRAM_API_KEY=your_deepgram_api_key

# Cloudinary video uploads
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=your_unsigned_upload_preset
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:9002](http://localhost:9002).

## Available Scripts

```bash
npm run dev          # Start the Next.js development server on port 9002
npm run build        # Create a production build
npm run start        # Start the production server
npm run typecheck    # Run TypeScript type checking
npm run lint         # Run the configured Next.js linter
npm run genkit:dev   # Start the Genkit development server
npm run genkit:watch # Start Genkit in watch mode
```

## Google Authentication

To enable Google sign-in:

1. Create a Google OAuth 2.0 client in Google Cloud Console.
2. Add `http://localhost:9002/api/auth/callback/google` as an authorized redirect URI for local development.
3. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in `.env.local`.

## Cloudinary

Interview video analysis can use Cloudinary for uploads. Create an unsigned upload preset and set `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` and `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET`.

See [CLOUDINARY_SETUP.md](CLOUDINARY_SETUP.md) for detailed setup instructions.

## Project Structure

```text
src/
  ai/          Genkit flows and AI integrations
  app/         Next.js routes and API handlers
  components/  Reusable and feature UI components
  hooks/       Client-side React hooks
  lib/         Authentication, database, and service utilities
  types/       Shared TypeScript definitions
docs/          Product blueprint
public/        Static assets
```

## Production

Build and run the application:

```bash
npm run build
npm run start
```

Configure the same environment variables for your deployment platform, replacing `NEXTAUTH_URL` and OAuth redirect URLs with your production domain.
