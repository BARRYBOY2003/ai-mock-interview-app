# AI Mock Interview

Practice job interviews with a voice AI interviewer. Upload your résumé or paste a job description, get tailored questions, answer out loud, then receive written feedback.

Built 11/2025.

## Stack

- **Next.js 16 / React 19 / TypeScript**, Tailwind and shadcn/ui
- **Clerk** for sign-in
- **Convex** for the database (users and interview sessions)
- **ImageKit** for résumé uploads
- **n8n** workflow that generates the interview questions
- **Vapi** for the real-time voice interviewer
- **Google Gemini** for the feedback report (`/api/generate-feedback`)

## Flow

1. Sign in, then create an interview from a résumé (PDF upload) or a job description.
2. `/api/generate-interview-questions` calls the n8n workflow and stores the questions in Convex.
3. `/interview/[id]/start` opens a Vapi voice call that asks the questions.
4. The transcript is sent to Gemini, which returns feedback.

## Run it

```bash
npm install
npx convex dev
npm run dev
```

Environment variables (`.env.local`): Clerk keys, `NEXT_PUBLIC_CONVEX_URL`, `NEXT_PUBLIC_VAPI_KEY`, `IMAGEKIT_PUBLIC_KEY`, `IMAGEKIT_PRIVATE_KEY`, `IMAGEKIT_URL_ENDPOINT`, `GEMINI_API_KEY`.
