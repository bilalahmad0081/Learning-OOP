# Learning OOP

An AI learning coach in a single web page. Tell it what you want to learn, and it maps the skills you need, measures where you are now, builds a day-by-day or week-by-week plan, tests you with quizzes and practical assignments, and tracks your progress up to a final project.

Built by Bilal Ahmad.

## What it does

### 1. Pick a subject
Fill in one blank: *"I want to learn ____. Give me the tools and topics I need to cover."*
A fixed prompt keeps every user focused and gives consistent results. Quick picks are included (Data Analytics, Python, CRM Automation, and more).

### 2. Map your current skills
- The coach lists 6–10 skills and tools for the subject, tagged **Core** or **Optional**.
- For each skill you already have, set your level with a **0–100% slider**, or take a **5-question test** that sets the level for you and marks it **Verified**.
- **"I'm starting fresh"** resets every skill to 0% for a brand-new subject.
- **Add skill** lets you include any tool the coach missed.
- Optional skills can be left out of the plan.
- Your overall starting level (0–100) updates live.

### 3. Set a target
Choose a target level (Beginner 35% → Expert 100%), a deadline (14–180 days), day-by-day or week-by-week, and study hours per day.

### 4. Follow the plan
Each day or week includes:
- a short summary and study steps
- YouTube and article links (built as searches, so they never break)
- a small practice exercise

### 5. Tests and assignments
The coach chooses the format that fits the topic:
- **Quiz** for theory (5 multiple-choice questions)
- **Assignment** for hands-on skills (practical tasks you do in the tool, then explain your steps, formulas, queries, code and results; you can add a link to your work)
- **Quiz + assignment** when both matter

Each submission gets a score, short feedback and an achievement level (Needs work, Almost there, Good, Excellent). A unit counts as complete only at **70% or more**; below that you retry with a new test.

### 6. Dashboard
- Knowledge meter (0–100) against your target
- Current and best daily streak, plus a 28-day activity strip
- Each skill's starting level vs now
- Full test history

### 7. Live report
A separate report page that updates after every test: strengths, weak areas, latest feedback, per-skill progress, and a **Copy report** button.

### 8. Final project
Unlocks when every unit is passed. The coach sets a project that combines all your skills, grades it per skill, and gives a follow-up **training plan** for your weak areas.

### 9. Settings
- 8 themes (System, Light, Dark, Mint, Sand, Peach, Sky, Forest)
- **Make your own theme** from 3 colours, with a live preview and a readability check
- Collapsible sidebar on computers, ☰ menu on phones
- Edit skills, change target, or start a new subject (one subject at a time)

## How to use it

Learning OOP is built to run as a **Claude artifact** on claude.ai. There:
- each person uses **their own Claude account** for the AI coach (they approve it on first use)
- progress is saved privately per user and syncs across devices
- anyone not signed in sees a **Sign in to Claude** prompt; the API key option never appears there

### Running it elsewhere (GitHub Pages or your computer)
Open `index.html` in a browser, or turn on GitHub Pages for this repo. Outside claude.ai the AI coach needs **your own API key**:

1. Open **Settings → AI connection**.
2. Choose a provider:
   - **Anthropic (Claude)**: paste your Anthropic API key; the model defaults to `claude-sonnet-5-5`.
   - **OpenAI-compatible**: enter the base URL (OpenAI, OpenRouter, or another compatible service), the model id and your key. OpenRouter gives access to many models with one key.
3. Click **Save and test**.

Notes:
- The key is stored only in your browser (`localStorage`), never in the code or on GitHub.
- Usage is billed by your provider.
- Don't save a key on a shared computer. Use **Remove key** when you're done.
- Some providers block requests sent directly from a browser; the test tells you if yours does.
- Progress is saved in that browser only.

## Tech
- One self-contained `index.html`: HTML, CSS and plain JavaScript, no build step
- Fonts: Space Grotesk and Inter (Google Fonts)
- On claude.ai: uses the Claude artifact runtime (`claude.use("sample")` for AI, `claude.use("db")` for per-user storage)
- Elsewhere: calls the Anthropic or an OpenAI-compatible API with the user's own key, and saves progress in `localStorage`

## Contributing
Contributions are welcome through pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md). Every change is reviewed by the maintainer before it is merged.

## Limits
- The coach's knowledge of tools is current to its training data, not live web data. Use **Add skill** for anything newer.
- The coach can't open links; assignments are graded on your written explanation.
