# AI-Customer-support-Agent
AI Conversational Agent with Prompt Optimization &amp; Workflow Integration
AI Resume Tester — progress summary
The project is a responsive, dark-themed demo website for comparing resume text with a job description. Its orbit illustration rotates as the page scrolls.
What’s implemented
- Resume and job description text fields, plus sample job descriptions.
- A backend scoring endpoint that returns a demo match score, skills found in both texts, missing skills, and suggestions.
- An AI career coach interface connected to a backend chat endpoint.
- Server-side API key configuration; the key is not exposed in the browser.
- Input limits, basic rate limiting, and no local saving of resume or chat content.
- A .env.example, .gitignore, and README with setup, architecture, limitations, and a course presentation outline.
- A simple Node.js server with no third-party packages.
How to run it
From the project folder, run pnpm start, then open http://localhost:3000. The server is currently running in this session.
Current limitation
Scoring works without an API key. Live AI chat replies require an OpenAI API key in a local .env file; the project includes .env.example as a template. The score is a demo keyword estimate, not a real employer ATS prediction.
