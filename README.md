# claude-prompt-techniques

# Claude Prompt Techniques — Practical Guide

> 3 structured ways to get better results from Claude: `/ghost`, Artifacts, and OODA.  
> Built and documented by [Syeda Qurrat ul Ain](https://qurrat-portfolio.vercel.app) — AI Developer, GIAIC Graduate, Anthropic MCP Certified.

---

## What This Repo Is

A clean, no-BS reference for three Claude prompt techniques that most people don't use properly — either because they think they're magic commands, or because they've never heard of them.

This repo includes:
- Clear explanation of each technique
- Copy-paste prompt templates
- Real use cases
- What to expect (and what NOT to expect)

---

## Table of Contents

- [Technique 1: /ghost](#1-ghost)
- [Technique 2: Artifacts](#2-artifacts)
- [Technique 3: OODA](#3-ooda)
- [Quick Reference Table](#quick-reference)
- [How to Use This Repo](#how-to-use-this-repo)
- [Author](#author)

---

## 1. /ghost

### What It Is

A **prompt framing technique** that shifts Claude's tone to something more natural, conversational, and human-like.

⚠️ **Important:** `/ghost` is NOT an official Anthropic slash command. Claude has no command parser that executes `/ghost` as code. It works because prefixing your prompt this way signals to the model to adjust its writing style. Think of it as a tone instruction, not a system command.

### When to Use It

- Social media captions
- Email drafts and cold DMs
- Blog posts and intros
- LinkedIn content
- Any writing that should sound human, not like a chatbot

### Template

```
/ghost [your request here] — tone: [simple / friendly / persuasive / casual]
```

### Example Prompts

```
/ghost Write a LinkedIn post about why AI developers should learn prompt engineering. 
Keep it conversational, no buzzwords.
```

```
/ghost Draft a cold DM to a potential freelance client who runs an e-commerce store. 
Tone: confident but not pushy.
```

### What to Expect

✅ More natural-sounding output  
✅ Less structured/robotic phrasing  
❌ Does NOT guarantee accuracy — always fact-check  
❌ Does NOT work as a Claude system command  

---

## 2. Artifacts

### What It Is

An **official Claude feature** (Free, Pro, and Team plans — including mobile) that renders code, web apps, documents, and diagrams inside a dedicated side workspace instead of plain chat text.

This is the only one on this list that's an actual Anthropic product feature.

### When to Use It

- Building web apps or tools
- Creating dashboards or trackers
- Writing and previewing code
- Designing UI components
- Any output you want to run, preview, or iterate on

### Template

```
Build [what you want] using [tech stack].
Add [specific features].
Output as an Artifact.
```

### Example Prompts

```
Build a student expense tracker using HTML, CSS, and JavaScript.
Add category filters and a monthly spending bar chart.
Output as an Artifact.
```

```
Create a responsive portfolio landing page with a hero section, skills grid, and contact form.
Use a dark theme. Output as an Artifact.
```

### Iteration Workflow

After Claude generates the Artifact, follow up with specific changes:

```
Add dark mode toggle.
```
```
Make it mobile responsive.
```
```
Replace the chart library with Chart.js.
```

### What to Expect

✅ Live preview of rendered output  
✅ Editable side workspace  
✅ Faster iteration without re-prompting from scratch  
❌ Complex apps still need manual review and testing  
❌ Not a replacement for a real dev environment for production code  

---

## 3. OODA

### What It Is

A **structured decision-making framework** originally developed by Colonel John Boyd for military strategy — now widely used in product, business, and learning contexts.

**O**bserve → **O**rient → **D**ecide → **A**ct

By applying this to Claude prompts, you get structured analysis instead of generic advice.

### When to Use It

- Career planning or study strategy
- Startup or product idea validation
- Technical architecture decisions
- Any complex situation where you need thinking, not just tips

### Template

```
OODA: [describe your situation clearly]
Analyze this and give me a structured response across all four stages: 
Observe, Orient, Decide, Act.
```

### Example Prompts

```
OODA: I'm preparing for GATE and job placements at the same time but keep losing focus.
Analyze my situation and give me a step-by-step action plan.
```

```
OODA: I'm a freelance developer with no clients yet. I have a portfolio but low LinkedIn visibility.
Help me prioritize what to work on this month.
```

### What to Expect

✅ Structured analysis of your actual situation  
✅ Prioritized action plan with reasoning  
✅ Better than generic listicle advice  
❌ Still requires your own judgment — Claude doesn't know everything about your context  
❌ Quality depends on how clearly you describe the situation  

---

## Quick Reference

| Technique | Type | Best For | Output |
|-----------|------|----------|--------|
| `/ghost` | Prompt framing technique | Writing, posts, DMs, emails | Human-like tone |
| `Artifacts` | Official Claude feature | Apps, code, dashboards | Live editable workspace |
| `OODA` | Decision framework | Planning, strategy, problem-solving | Structured analysis + action plan |

---

## How to Use This Repo

1. **Clone the repo**
```bash
git clone https://github.com/your-username/claude-prompt-techniques.git
cd claude-prompt-techniques
```

2. **Browse the `/prompts` folder** for copy-paste templates organized by technique

3. **Check `/examples`** for real before/after prompt comparisons

4. **Contribute** — if you've found a prompt pattern that works well, open a PR

---

## Folder Structure

```
claude-prompt-techniques/
├── README.md
├── prompts/
│   ├── ghost-prompts.md
│   ├── artifacts-prompts.md
│   └── ooda-prompts.md
├── examples/
│   ├── ghost-examples.md
│   ├── artifacts-examples.md
│   └── ooda-examples.md
└── CONTRIBUTING.md
```

---

## Author

**Syeda Qurrat ul Ain**  
AI Developer | Claude API | Next.js | GIAIC Graduate | Anthropic MCP Certified

- 🌐 Portfolio: [qurrat-portfolio.vercel.app](https://syedaqurratai.vercel.app/)
---

## License

MIT — use freely, credit appreciated.

---

*If this helped you, consider starring the repo ⭐ — it helps others find it.*
