# 🔍 AI Fact-Check Agent (Truth Layer)

## Overview
The Fact-Check Agent is an automated, AI-powered truth layer built to verify statistical, historical, and financial claims found in marketing documents. It extracts claims from uploaded PDFs, cross-references them against live web data, and flags them as Verified, Inaccurate, or False.

Built entirely on the Next.js stack, this application utilizes Route Handlers and the Vercel AI SDK to seamlessly orchestrate document parsing, LLM reasoning, and live internet search without the need for a separate backend server.

## 🚀 Tech Stack
* **Framework:** Next.js (App Router)
* **Language:** TypeScript
* **Styling:** Tailwind CSS
* **AI Orchestration:** Vercel AI SDK
* **LLM Provider:** Groq
* **Document Processing:** `pdf-parse`

## ✨ Features
1. **PDF Extraction:** Parses uploaded PDF documents to extract strictly verifiable claims (numbers, dates, stats) via server-side processing.
2. **Autonomous Verification:** Triggers a server-side AI agent to evaluate claims.
3. **Verification Dashboard:** Renders a clean UI displaying the extracted claim, its truth status, the corrected fact, and the source URL.

## How it Works (The Flow)
1. **Upload:** User drags and drops a PDF into the frontend interface.
2. **Extract:** The Next.js API route receives the file and extracts the raw text using `pdf-parse`.
3. **Analyze:** The backend sends the extracted text to Groq via the Vercel AI SDK with a strict system prompt.
4. **Format:** Groq returns a clean JSON array classifying each claim as Verified, Inaccurate, or False.
5. **Display:** The React frontend receives the JSON and displays the results in a table, showing the original claim, the real fact, and the source link.