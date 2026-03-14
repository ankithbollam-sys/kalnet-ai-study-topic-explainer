# KALNET AI Study Topic Explainer

A web application where students enter a study topic and receive a simple AI-generated explanation.

## How AI API was used

This project uses **OpenRouter API** with the free `google/gemma-3-4b-it` model. The Next.js API route at `/api/explain` sends the user's topic to OpenRouter and returns a student-friendly explanation.

## Tech Stack

- Next.js (App Router) + TypeScript
- Tailwind CSS
- OpenRouter API (free tier)
- Deployed on Vercel

## Setup Instructions

1. Clone the repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/kalnet-ai-explainer
   cd kalnet-ai-explainer
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create `.env.local` and add your OpenRouter API key:
   ```
   OPENROUTER_API_KEY=your_key_here
   ```
   Get a free key at: https://openrouter.ai

4. Run locally:
   ```bash
   npm run dev
   ```

5. Open http://localhost:3000
