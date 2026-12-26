# Alpha Male AI

This file is read at the start of every Claude Code session. Keep it short.

## Token efficiency rules

Goal: minimise unnecessary token use, API cost and context without compromising code quality.

**Before every action, ask: is this necessary to complete the user's request? If not, don't do it.**

1. **Model selection:** Haiku for simple tasks and quick questions. Sonnet for everyday coding, debugging and implementation. Opus only for complex reasoning, architecture and difficult problems.
2. **Context:** Don't scan the entire project unnecessarily; inspect only files relevant to the current task. Don't read generated folders (`node_modules`, `dist`, `build`). Don't reread files already understood. Use `/compact` when a conversation gets lengthy. Start a new conversation for an unrelated task.
3. **Coding:** Identify the relevant files before changing anything. Make targeted changes, not whole-file rewrites. Preserve existing functionality and architecture. Don't modify unrelated components. Avoid unnecessary refactoring or feature additions. Reuse existing components, functions and styles.
4. **Testing:** Run only tests relevant to the change. Don't run the full suite repeatedly, or rerun passing tests unless something changed. Report errors concisely.
5. **Communication:** Keep responses short and factual. No lengthy explanations of straightforward changes. Don't repeat what is established. Summarise what changed, which files were modified and any outstanding issues. Ask questions only when clarification is genuinely necessary.
6. **Documentation:** Keep the project guide below up to date. Update it when a significant architectural change occurs.
7. **Task management:** Break large tasks into small independent stages: understand the requirement, identify relevant files, implement, run targeted tests, report completion. Skip unnecessary planning or investigation for straightforward tasks.

Prioritise efficient execution, minimal context, targeted code changes and reliable results.

## Project guide

**Overview:** Alpha Male AI, a question-and-answer and self-assessment app for men. Live at rizz-app-azure.vercel.app. Its sister app is RingReady (repo `Reation`).

**Stack:** Vite 5 with plain HTML, CSS and JavaScript modules. No AI service: answers come from a local question bank. No tests.

**Key files**
- `index.html`: all screens (onboarding, popular, chat, assessment, books).
- `main.js`: state and behaviour. `questions.js`: the question bank (170 KB; search it, don't read it whole).
- `design.css`: the design system. `style.css`: the rest of the styles.
- Don't read these: `ALPHA AI.txt` (4 MB), `rizz new.txt`, `rizz_fixed.txt`, `alpha new ams.pdf`. They are source material, not part of the app.

**Conventions:** Add content to `questions.js` in the same shape as the existing entries. Use the variables in `design.css`.

**Build and deploy:** `npm install`, `npm run dev`, `npm run build` (into `dist/`). The live version (Vercel project `rizz-app`) was uploaded from a computer in March 2026 and its design differs from `main`. **Don't promote a build of `main` to production** without asking the owner which version they want. Production is rolled back to the uploaded version, so pushes to `main` build but don't go live.

**Limitations:** The names differ: repo `ALPHA-MALE-AI`, package and Vercel project `rizz-app`. This repository is public.
