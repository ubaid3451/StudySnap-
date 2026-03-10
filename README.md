# 📚 StudySnap – AI Notes Summarizer

> **Turn your messy lecture notes into clear summaries, quizzes, and beginner-friendly explanations — powered by Google Gemini AI (free tier).**



## ✨ Features

| Feature | Description |
|---|---|
| **📝 Notes Input** | Paste or type your raw lecture notes with live word & character count |
| **✅ AI Summary** | Generates structured bullet-point summaries grouped by topic |
| **🧩 Quiz Generator** | Creates 5 interactive MCQ questions with instant answer feedback |
| **💡 Simple Explanation** | Explains complex topics in beginner-friendly language with analogies |
| **📋 Copy Output** | One-click copy of any AI response to clipboard |
| **⬇️ Download as .txt** | Export any output as a datestamped `.txt` file |
| **🌙 Dark / Light Mode** | Toggle theme with preference saved in `localStorage` |
| **🔔 Toast Notifications** | Non-intrusive feedback toasts for every action |
| **⚙️ API Key Settings** | Secure modal to enter and store your Gemini API key locally |
| **⌨️ Keyboard Shortcut** | `Ctrl + Enter` to quickly trigger Summarize |

---

## 🚀 Getting Started

### 1. Prerequisites

You need a **free Google Gemini API key** — no billing required.

- Sign in at [aistudio.google.com](https://aistudio.google.com/app/apikey)
- Click **Create API Key**
- Copy the key (starts with `AIza…`)

### 2. Run the App

No installation, no build step — just open the file:


### 3. Enter Your API Key

When you open the app for the first time, the **Settings modal** will appear automatically.

1. Paste your Gemini API key (starts with `AIza…`) into the input field
2. Click **💾 Save Key**
3. Your key is saved in `localStorage` — it stays there between sessions

### 4. Use the App

1. **Paste** your lecture notes into the left panel
2. Click one of the three action buttons:
   - **✨ Summarize** — Get bullet-point key takeaways
   - **🧩 Generate Quiz** — Test yourself with 5 MCQs
   - **💡 Explain Simply** — Get a plain-English breakdown
3. View results in the right panel tabs
4. **Copy** or **Download** your output

---

## 🗂️ Project Structure

```
d:\Studysnap\
├── index.html      # The entire app — HTML + CSS + JavaScript in one file
└── README.md       # This file
```

> StudySnap is intentionally a **zero-dependency, single-file** application.  
> No npm, no bundler, no framework — just open it in a browser.

---

## 🤖 AI Integration

StudySnap uses the **Google Gemini API** directly from the browser via `fetch()`. The free tier (via Google AI Studio) is generous with no billing required.

### Model
```
gemini-2.0-flash
```

### Endpoint
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={API_KEY}
```

### System Prompts

Each button sends a different tailored system prompt to shape the AI's output:

| Button | System Prompt |
|---|---|
| **Summarize** | *"You are a study assistant. Summarize the following notes into clear bullet points grouped by topic…"* |
| **Generate Quiz** | *"Generate exactly 5 multiple choice questions from these notes. Format: Q, A, B, C, D, and correct answer…"* |
| **Explain Simply** | *"Explain the following notes as if teaching a beginner. Use simple language and analogies…"* |

### Request Body Format

```js
{
  system_instruction: {
    parts: [{ text: 'System prompt here' }]
  },
  contents: [{
    parts: [{ text: 'User notes here' }]
  }],
  generationConfig: {
    maxOutputTokens: 2048,
    temperature: 0.7
  }
}
```

### Response Parsing

```js
// Extract text from Gemini response
const text = data?.candidates?.[0]?.content?.parts?.[0]?.text || '';
```

> ⚠️ **Security Note:** Your API key is stored only in your browser's `localStorage`. It is never sent to any server other than `generativelanguage.googleapis.com`. Do not share your `index.html` localStorage data with others.

---

## 🎨 Design System

| Token | Value |
|---|---|
| **Primary Accent** | `#6c63ff` (violet) |
| **Accent Light** | `#a29bfe` |
| **Success Green** | `#00d68f` |
| **Error Rose** | `#ff6b6b` |
| **Font** | [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts |
| **Border Radius** | `8px` → `28px` (sm → xl scale) |
| **Dark BG** | `#0d0e1a` |
| **Light BG** | `#f0f0fc` |

### UI Highlights
- **Glassmorphism** sticky header with `backdrop-filter: blur`
- **Ambient blob** background animations via CSS keyframes
- **Dual-ring loading spinner** with counter-rotation
- **Interactive quiz cards** — click an option to reveal correct/wrong state with color feedback
- **Slide-in toast** notifications with auto-dismiss
- **Animated tab underline** indicators

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Enter` | Trigger **Summarize** |
| `Escape` | Close Settings modal |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Structure** | HTML5 (semantic, accessible) |
| **Styling** | Vanilla CSS (custom properties, animations, flexbox/grid) |
| **Logic** | Vanilla JavaScript (ES2020+, no dependencies) |
| **AI** | [Google Gemini API](https://ai.google.dev/) — free via AI Studio |
| **Fonts** | Google Fonts — Inter |
| **Storage** | Browser `localStorage` (API key + theme preference) |

---

## 📋 Output Formats

### Summary Tab
Rendered as formatted markdown with `##` topic headers and bullet points.

### Quiz Tab
Rendered as interactive question cards. Click an option to:
- ✅ Highlight the **correct answer** in green
- ❌ Mark your **wrong pick** in red (if incorrect)

*(Each question can only be answered once per session.)*

### Simple Explanation Tab
Rendered as readable prose with `##` section headings.

---

## 🔧 Customization

### Change the AI Model
In `index.html`, find the `GEMINI_MODEL` constant near the top of the script and update it:

```js
const GEMINI_MODEL = 'gemini-1.5-pro';  // or any Gemini model
```

Available free-tier models: `gemini-2.0-flash` (default, fastest), `gemini-1.5-flash`, `gemini-1.5-pro`.

### Change System Prompts
Find the `SYSTEM_PROMPTS` object near the top of the `<script>` tag:

```js
const SYSTEM_PROMPTS = {
  summary: 'Your custom summary prompt here…',
  quiz:    'Your custom quiz prompt here…',
  explain: 'Your custom explain prompt here…'
};
```

### Change the Accent Color
Update `--accent` in the `:root` CSS block:

```css
:root {
  --accent: #your-color;
  --accent-light: #lighter-variant;
}
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---|---|
| *"Set your Gemini API key first"* error | Click ⚙️ and enter your Gemini API key |
| *"Gemini keys start with AIza"* error | Make sure you copied the full key from aistudio.google.com |
| API returns 400 Bad Request | Your notes may be empty or malformed — check the input |
| API returns 403 Forbidden | Your API key is invalid or restricted — generate a new one at AI Studio |
| API returns 429 Too Many Requests | You've hit the free-tier rate limit — wait a moment and try again |
| Blank output | Check your browser console (`F12`) for network errors |
| Quiz doesn't render as cards | The model returned an unexpected format — output falls back to markdown |

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🙏 Acknowledgements

- [Google DeepMind](https://deepmind.google) for the Gemini API and free AI Studio access
- [Google Fonts](https://fonts.google.com) for the Inter typeface
- Built with ❤️ for students everywhere
