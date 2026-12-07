# FIT79 · Road to 79 kg

A simple phone app for my gym and diet plan: **103 kg → 79 kg**, starting 3 December 2026 at Infinity Avenger Fitness Gym. It also has a **Female · 65 kg** profile with its own plan and data.

Open the app: **https://thinkneer.github.io/FIT79/** (once GitHub Pages is switched on, see below).

## What it does

- **Profiles:** the first screen asks Male · 79 kg or Female · 65 kg; switch any time from the button on Home. Each profile keeps its own weights, workouts and meals, and saves to its own file (`progress.json` / `progress-female.json`).
- **Week (male):** Mon upper, Tue lower, Wed upper, Thu lower, **Fri complete rest**, **Sat cricket day**, Sun cardio and abs (months 3–6: recovery and shadow-bowling technique).
- **Home** shows this week, Monday to Sunday. Today has a blue border. Tap a day to open it.
- **Every session** starts with a quick tennis-elbow check (0–10) and adjusts the advice on sore days. Every gripping exercise shows an elbow-safe tip, and a 3-stage elbow rehab routine is built in.
- **Fast bowler:** every session carries short blocks for core, rotation, hamstrings (Nordics), groin (Copenhagen), calves, shoulder and, from month 3, jumps. **Saturday is cricket day**: bowling that builds about 15% a week with a ball counter, and running that goes walk → run-walk → strides → sprints → repeat-sprint overs. Overall goal → **Bowler** shows the balls-per-week chart and elbow trend.
- **A day** walks you through one step at a time: warm-up → exercise 1 → **Done — next** → exercise 2 → … → cool-down. It remembers where you stopped.
- **Each exercise** shows sets, reps, rest time, a small looping line animation of the movement (tap to pause; still picture if the phone is set to reduce motion), how to do it, and a safer swap if it hurts. Tap a set circle when you finish it and the rest timer starts on its own. Write down the weight you used; next time it shows what you lifted.
- **Meals** (inside each day) follows the trainer's diet timetable. Lines in blue are protein I added to protect muscle. Tick meals and water glasses as you go.
- **Weight**: update it on Home whenever you weigh. Every value is kept, and the app always tells you if you are **on track, ahead or behind** the path to 79 kg (using your 7-day average once you have 3 weigh-ins in a week).
- **Overall goal** holds everything else: the 6-month roadmap, diet rules, progression rules, recovery, and the tracker (full weight history with status per entry, chart, daily habits).
- Works offline in the gym. On the phone, use **Add to Home Screen** to open it like an app.
- Day and night mode, and a help page behind the **(i)** button.

## Switch on GitHub Pages (one time)

1. Repo **Settings → Pages**.
2. Source: **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute the app is live at https://thinkneer.github.io/FIT79/

## Save progress into this repo (one time, on the phone)

The app **loads** `progress.json` from this repo automatically every time it opens, on any device, no setup. **Saving** to the repo needs a GitHub key once per device (GitHub doesn't let a website write to a repo without one, and a key published in a public repo is cancelled automatically). The app asks on first open:

1. On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories → FIT79**.
3. Permissions: **Contents → Read and write**. Generate and copy the token.
4. In the app: **(i) → Save progress to GitHub**. User and repo are already filled in (`thinkneer` / `FIT79`). Paste the token, tap **Connect and sync**.

After that the app saves `progress.json` to the repo in batches while you use it, and straight away when you close or switch away from the app. Changes made on two devices are merged, not overwritten. The token stays on the phone only and is never written to the repo.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (one file, no database, no outside libraries) |
| `progress.json` | Male progress: weigh-ins, finished sessions, weights lifted, meals, water, habits, elbow checks, balls bowled. Written by the app |
| `progress-female.json` | Female progress (created the first time that profile saves) |
| `docs/PLAN.md` | The plan in plain text: goal, weekly timetable, diet, rules |
| `trainer/` | The trainer's original Level 1 workout and diet sheets |
| `sw.js`, `manifest.webmanifest`, `icon.svg` | Offline support and the home-screen icon |

## Safety

Stop and get medical help for chest pain or tightness, dizziness, fainting, or breathlessness far beyond the effort. Check with a doctor first if you have blood pressure, sugar, heart, knee or back problems.
