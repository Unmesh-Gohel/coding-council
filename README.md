# 🧠 Coding Council

A **5-model collaborative AI coding assistant** inspired by [karpathy/llm-council](https://github.com/karpathy/llm-council). Instead of asking one AI, a council of specialized models analyzes your task, codes in parallel, and synthesizes the best solution.

![Coding Council](./docs/preview.png)

## How It Works

```
User Prompt
    │
    ▼
┌─────────────────────┐
│  Stage 1: ANALYZER  │  Claude 3.5 Sonnet
│  Breaks down prompt │  → language, complexity,
│  into structured    │    edge cases, approach
│  spec               │
└────────┬────────────┘
         │
         ▼
┌────────────────────────────────────────────────┐
│           Stage 2: PARALLEL CODERS             │
│  GPT-4o          Gemini 1.5 Pro   DeepSeek R1  │
│  Clean + typed   Perf-optimized   Robust + tests│
└────────────────────┬───────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  Stage 3+4: CHAIRMAN  │  Claude 3 Opus
         │  Scores each solution │  → debug, review,
         │  Identifies bugs      │    synthesize
         │  Synthesizes best     │
         └───────────────────────┘
                     │
                     ▼
            ★ Final Best Code
```

## Features

- **Parallel execution** — 3 coders run simultaneously, not sequentially
- **Structured analysis** — prompt is parsed into language, complexity, concepts, edge cases
- **Per-model scoring** — chairman scores each solution and calls out bugs
- **Synthesis** — final code combines the strongest parts of all 3
- **Tabbed output** — inspect each model's raw solution individually
- **One-click copy** — copy any code block instantly
- **Dark UI** — clean terminal aesthetic

## Quick Start

### Option A: Open directly in Claude.ai

This is a single-file app that runs inside Claude.ai via the Anthropic API.

1. Open `frontend/index.html` in Claude.ai as an artifact
2. Type your coding task
3. Hit **Run Council**

### Option B: Serve locally

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/coding-council.git
cd coding-council

# Serve frontend (any static server works)
npx serve frontend
# or
python3 -m http.server 8080 --directory frontend
```

Then open `http://localhost:8080`.

> **Note:** The app calls the Anthropic API directly from the browser. You need to be running it inside Claude.ai for the API calls to work (no key required there), or you'll need to add your own API key in `frontend/index.html`.

## Adding Your Own API Key (Self-Hosted)

In `frontend/index.html`, find the `callClaude` function and add your key to the headers:

```js
headers: {
  "Content-Type": "application/json",
  "x-api-key": "sk-ant-YOUR_KEY_HERE",        // add this
  "anthropic-version": "2023-06-01",            // add this
  "anthropic-dangerous-direct-browser-ipc": "true" // add this for browser
},
```

Get your key at [console.anthropic.com](https://console.anthropic.com).

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | Vanilla HTML/CSS/JS (single file) |
| Fonts | JetBrains Mono + Syne (Google Fonts) |
| API | Anthropic `/v1/messages` |
| Model | `claude-sonnet-4-20250514` (all council roles simulated) |
| Hosting | Static — deploy anywhere |

## Customizing the Council

In `frontend/index.html`, find the `COUNCIL` array and `coderStyles` array to change model names/roles. To actually route to different models via OpenRouter, replace the `callClaude` function with an OpenRouter call:

```js
async function callClaude(system, user, model = "openai/gpt-4o") {
  const resp = await fetch("https://openrouter.ai/api/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${OPENROUTER_KEY}`
    },
    body: JSON.stringify({
      model,
      messages: [
        { role: "system", content: system },
        { role: "user", content: user }
      ]
    })
  });
  const data = await resp.json();
  return data.choices[0].message.content;
}
```

## Deploy to Vercel / Netlify

```bash
# Vercel
npx vercel --prod frontend/

# Netlify
netlify deploy --dir frontend --prod
```

## Roadmap

- [ ] Real multi-model routing via OpenRouter
- [ ] Language/framework selector
- [ ] Re-run individual models
- [ ] Diff view comparing solutions
- [ ] Export final code as file
- [ ] Conversation history / session persistence
- [ ] Backend proxy to hide API keys

## Inspiration

Built on the ideas from [karpathy/llm-council](https://github.com/karpathy/llm-council) — instead of answering questions with a council, this applies the pattern specifically to coding tasks with role specialization (analyzer → coders → debugger/chairman).

## License

MIT — do whatever you want with it.


---

**Built by [Unmesh Gohel](https://www.linkedin.com/in/unmesh-gohel-496044a0), founder of [Versatile AI](https://www.versatileaisolutions.com).**
I build AI automation systems for growing businesses. Want something like this for your team? [Book a call](https://www.versatileaisolutions.com).
