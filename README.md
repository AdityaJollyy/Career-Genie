<p align="center">
  <img src="public/banner.png" alt="Career Genie" width="100%" />
</p>

# Career Genie

An AI career coach that gives you industry insights, builds your resume, writes cover letters and runs mock interviews, all tuned to your industry and skills.

## What it does

You sign in, pick your industry and sub-industry, and add your experience, skills and a short bio. Career Genie then uses Google Gemini to:

- Build a live **industry insights** dashboard for your field (salary ranges, growth, demand, skills, trends).
- Help you write and polish a **resume** in Markdown and export it as a PDF.
- Write **cover letters** for a specific company and job description.
- Quiz you with **mock interview questions** and tell you what to work on.

Everything is personalised from your onboarding profile, so a software engineer and a nurse see different insights, questions and suggestions.

## Features

### Industry insights dashboard
- Salary ranges (min, median, max) per role, shown as a bar chart.
- Growth rate, demand level (High / Medium / Low) and market outlook (Positive / Neutral / Negative).
- Top skills, key industry trends and recommended skills to learn.
- Insights are stored per industry and shared by every user in that industry.
- A scheduled background job refreshes every industry's insights once a week (Sunday 00:00).

### Resume builder
- Form with sections for contact info, summary, skills, work experience, education and projects.
- Switch between the form and a Markdown editor with live preview.
- "Improve with AI" rewrites a work experience, education or project description to be stronger and more specific to your industry.
- Saved to your account (one resume per user).
- Download as PDF from the browser.

### Cover letters
- Generate a letter (up to about 400 words) from a company name, job title and job description, using your profile.
- List, view, edit and delete your saved letters.

### Interview prep
- 10-question multiple-choice quizzes generated for your industry and skills.
- Each question comes with an explanation.
- Results are saved, and after a quiz the AI gives you a short improvement tip based on the questions you got wrong.
- Stats cards (average score, questions practised, latest score), a score-over-time chart and a list of past quizzes.

### Account and onboarding
- Sign up and sign in with Clerk.
- Onboarding form for industry, sub-industry, years of experience, skills and bio.
- Settings page to update your profile later.
- Dark theme by default.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router, Server Actions), React 19, React Compiler |
| Styling and UI | Tailwind CSS 4, shadcn/ui on Radix UI, lucide-react, next-themes, sonner |
| Auth | Clerk |
| Database | PostgreSQL with Prisma 7 (`@prisma/adapter-pg`) |
| AI | Google Gemini (`gemini-2.5-flash-lite`) through `@google/genai` |
| Background jobs | Inngest (weekly cron for industry insights) |
| Forms | react-hook-form + Zod |
| Charts and editors | Recharts, `@uiw/react-md-editor`, react-to-print |

## How it works

```mermaid
flowchart LR
    U[User] --> N[Next.js app]
    N -->|auth| C[Clerk]
    N -->|Server Actions| P[(PostgreSQL via Prisma)]
    N -->|prompts| G[Google Gemini]
    I[Inngest weekly cron] -->|/api/inngest| N
    I -->|refresh insights| G
    I --> P
```

- Pages under `/dashboard`, `/resume`, `/cover-letter`, `/interview` and `/onboarding` are protected by Clerk (`proxy.js`).
- On first visit, the signed-in Clerk user is copied into the `User` table (`lib/checkUser.js`).
- All data changes go through Server Actions in `actions/`. There is no separate REST API.
- The only API route is `/api/inngest`, which Inngest calls to run the weekly insights job.

### Data model (Prisma)

- `User`: Clerk id, email, name, industry, experience, skills, bio.
- `IndustryInsight`: one row per industry with salary ranges, growth, demand, skills, outlook, trends and the next update date.
- `Resume`: one Markdown resume per user.
- `CoverLetter`: company, job title, job description, generated content and status.
- `Assessment`: quiz score, questions with answers and explanations, category and improvement tip.

## Project structure

```
Career-Genie/
├── actions/                # Server Actions: user, dashboard, resume, cover-letter, interview
├── app/
│   ├── (auth)/             # Clerk sign-in and sign-up pages
│   ├── (main)/             # dashboard, resume, cover-letter, interview, onboarding, settings
│   ├── api/inngest/        # Inngest endpoint
│   ├── lib/                # Zod schemas and resume Markdown helpers
│   └── page.jsx            # Landing page
├── components/             # Header, landing page sections, shadcn/ui components
├── data/                   # Industries list and landing page content
├── hooks/                  # use-fetch hook for Server Actions
├── lib/                    # Prisma client, Clerk user sync, Inngest client and functions
├── prisma/                 # schema.prisma and migrations
├── public/                 # Images and logo
├── proxy.js                # Route protection with Clerk
└── prisma.config.mjs
```

## Getting started

### Prerequisites

- Node.js 20.9 or newer
- A PostgreSQL database (local, Supabase, Neon or similar)
- A [Clerk](https://clerk.com) application
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

### 1. Clone and install

```bash
git clone https://github.com/AdityaJollyy/Career-Genie.git
cd Career-Genie
npm install
```

`npm install` also runs `prisma generate`, which creates the Prisma client in `lib/generated/prisma`.

### 2. Add environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=
GEMINI_API_KEY=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
```

| Variable | What it is |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string, used by Prisma and the app |
| `GEMINI_API_KEY` | Google Gemini API key, read by `@google/genai` and the Inngest job |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key (from the Clerk dashboard) |
| `CLERK_SECRET_KEY` | Clerk secret key (from the Clerk dashboard) |

### 3. Create the database tables

```bash
npx prisma migrate deploy
```

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 5. (Optional) Run the weekly insights job locally

The dashboard works without this, because insights are created the first time a user in an industry finishes onboarding. To test the scheduled refresh, start the Inngest dev server in a second terminal:

```bash
npx inngest-cli@latest dev
```

It finds the app's `/api/inngest` endpoint, and you can trigger the `industry/insights.generate` event from its UI.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Start the production build |
| `npm run lint` | Run ESLint |

## Notes

- AI answers are generated by Gemini and can be wrong. Salary figures and trends are model estimates, not live market data.
- The landing page stats and testimonials are sample content.
