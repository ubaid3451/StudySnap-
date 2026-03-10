# 📚 StudySnap – AI Notes Summarizer

> **Turn your messy lecture notes into clear summaries, quizzes, and beginner-friendly explanations — powered by Claude AI.**

![StudySnap](https://img.shields.io/badge/StudySnap-AI%20Notes%20Summarizer-6c63ff?style=for-the-badge&logo=anthropic&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-Single%20File-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-claude--sonnet--4--5-black?style=for-the-badge&logo=anthropic)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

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
| **⚙️ API Key Settings** | Secure modal to enter and store your Anthropic API key locally |
| **⌨️ Keyboard Shortcut** | `Ctrl + Enter` to quickly trigger Summarize |

---

## 🚀 Getting Started

### 1. Prerequisites

You need a **free Anthropic API key** to use StudySnap.

- Sign up at [console.anthropic.com](https://console.anthropic.com)
- Navigate to **API Keys** → **Create Key**
- Copy the key (starts with `sk-ant-…`)

### 2. Run the App

No installation, no build step — just open the file:

```bash
# Option A: Double-click the file in File Explorer
d:\Studysnap\index.html

# Option B: Open via browser address bar
file:///d:/Studysnap/index.html
```

### 3. Enter Your API Key

When you open the app for the first time, the **Settings modal** will appear automatically.

1. Paste your Anthropic API key into the input field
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

StudySnap uses the **Anthropic Claude API** directly from the browser via `fetch()`.

### Model
```
claude-sonnet-4-5
```

### Endpoint
```
POST https://api.anthropic.com/v1/messages
```

### System Prompts

Each button sends a different tailored system prompt to shape the AI's output:

| Button | System Prompt |
|---|---|
| **Summarize** | *"You are a study assistant. Summarize the following notes into clear bullet points grouped by topic…"* |
| **Generate Quiz** | *"Generate exactly 5 multiple choice questions from these notes. Format: Q, A, B, C, D, and correct answer…"* |
| **Explain Simply** | *"Explain the following notes as if teaching a beginner. Use simple language and analogies…"* |

### Headers Required

The Claude API requires the following headers for direct browser access:

```js
{
  'Content-Type': 'application/json',
  'x-api-key': '<your-api-key>',
  'anthropic-version': '2023-06-01',
  'anthropic-dangerous-direct-browser-access': 'true'
}
```

> ⚠️ **Security Note:** Your API key is stored only in your browser's `localStorage`. It is never sent to any server other than `api.anthropic.com`. Do not share your `index.html` localStorage data with others.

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
| **AI** | [Anthropic Claude API](https://docs.anthropic.com/) |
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
In `index.html`, find the `callClaude` function and update the `model` field:

```js
model: 'claude-opus-4-5',  // or any Claude model
```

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
| *"Set your API key first"* error | Click ⚙️ and enter your Anthropic API key |
| *"Key should start with sk-ant"* error | Make sure you copied the full key from console.anthropic.com |
| API returns 401 Unauthorized | Your API key may be invalid or expired — generate a new one |
| API returns 429 Too Many Requests | You've hit the rate limit — wait a moment and try again |
| Blank output | Check your browser console (`F12`) for network errors |
| Quiz doesn't render as cards | The model returned an unexpected format — output falls back to markdown |

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🙏 Acknowledgements

- [Anthropic](https://anthropic.com) for the Claude API
- [Google Fonts](https://fonts.google.com) for the Inter typeface
- Built with ❤️ for students everywhere
