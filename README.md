# 🧠 Problem Solver AI Agent

உங்கள் பிரச்சனைக்கு AI-powered தீர்வு — Tamil & English support.

---

## 🚀 Option 1: Standalone HTML (எளிமையான வழி)

1. `index.html` file-ஐ download செய்யுங்கள்
2. Browser-ல் double-click செய்து திறங்கள்
3. உங்கள் Anthropic API Key உள்ளிடுங்கள்
4. Done! 🎉

**API Key எங்கே பெறுவது?**
→ https://console.anthropic.com/settings/keys

---

## ⚛️ Option 2: Next.js Project-ல் Merge பண்றது

### Step 1 — File copy பண்ணுங்கள்
```bash
# உங்கள் Next.js project folder-க்கு போங்கள்
cd your-nextjs-project

# Component-ஐ copy பண்ணுங்கள்
cp /path/to/ProblemSolverAgent.jsx src/components/ProblemSolverAgent.jsx
```

### Step 2 — API Key setup பண்ணுங்கள்
```bash
# .env.local file-ல் add பண்ணுங்கள்
echo "NEXT_PUBLIC_ANTHROPIC_KEY=sk-ant-api03-your-key-here" >> .env.local
```

### Step 3 — உங்கள் page-ல் use பண்ணுங்கள்
```jsx
// app/page.jsx (or pages/index.jsx)
import ProblemSolverAgent from "@/components/ProblemSolverAgent";

export default function Home() {
  return (
    <main>
      <ProblemSolverAgent />
    </main>
  );
}
```

### Step 4 — Run பண்ணுங்கள்
```bash
npm run dev
# → http://localhost:3000
```

---

## 🔧 Props

| Prop | Type | Description |
|------|------|-------------|
| `apiKey` | string | Anthropic API Key (optional — env variable use பண்ணலாம்) |

```jsx
// Directly pass key (dev only — production-ல் env use பண்ணுங்கள்)
<ProblemSolverAgent apiKey="sk-ant-..." />

// Or use env variable (recommended)
<ProblemSolverAgent />
```

---

## 📁 File Structure

```
problem-solver/
├── index.html              ← Standalone version (no setup needed)
├── ProblemSolverAgent.jsx  ← Next.js / React component
└── README.md               ← இந்த file
```

---

## ✨ Features

- 🗣️ Tamil & English support
- 🎬 Animated video player with step-by-step solution
- ⏯️ Play / Pause / Skip controls
- 🚀 Speed control (0.5x to 2x)
- 📝 Full detailed solution text
- 💡 Key tips & insights
- 🌙 Dark theme

---

## ⚠️ Important Notes

- API Key-ஐ GitHub-ல் push பண்ணாதீர்கள்
- `.env.local` file `.gitignore`-ல் இருக்கிறதா confirm பண்ணுங்கள்
- Production-ல் API calls-ஐ backend (Next.js API routes) மூலம் பண்ணுங்கள்

---

Made with ❤️ by Claude AI
