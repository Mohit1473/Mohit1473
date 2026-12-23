# Hi, I'm Mohit 👋

- 🎓 Master of Data Science student at RMIT University, Melbourne
- 🧠 Interested in machine learning, generative AI, AI agents, data analytics and security
- 🤝 Happy to connect about data, ML and AI work
- ✉️ Reach me at mohitsaiml2025@gmail.com

## Featured projects

### [Compass: train and tram trips across Victoria, answered from the data](https://github.com/Mohit1473/compass) · [Live demo](https://compass-y753.onrender.com)

![Compass answering a Deer Park to Richmond question](https://raw.githubusercontent.com/Mohit1473/compass/main/docs/screenshots/web-journey.png)

Compass is an AI agent for Melbourne's Metro, V/Line and tram commuters. Ask *"I live in
Deer Park. How do I get to Richmond by 9 tomorrow?"* and it finds your nearest station and
the latest train that still gets you there. The language model only words the answer:
every time and platform comes from the real timetable and live feeds, and code checks
each number before you see it.

- **Grounded answers:** a guard refuses any time, platform or percentage the data doesn't back
- **Trains, trams and the walk between them,** from any suburb, street or misspelt station name
- **"Use my location", privately:** never logged and never sent to the AI
- **Works when the AI doesn't:** Groq first, Gemini as backup, then rule-based answers from the timetable
- **Evaluated:** 63 of 63 test questions correct, 10 of 10 prompt injections resisted

`Python` `LLM agents` `Tool calling` `Groq` `Gemini` `GTFS` `SQLite` `Render` `GitHub Actions`

### [Lens: explainable resume screening](https://github.com/Mohit1473/lens) · [Live demo](https://lens-xr1e.vercel.app)

![Lens in motion](https://raw.githubusercontent.com/Mohit1473/lens/main/docs/screenshots/web-motion.gif)

Lens ranks resumes against a job description and shows exactly why each candidate scored
the way they did, with quotes from the resume as evidence. A person always makes the
final decision.

- **Explainable scoring:** 65% skills, 20% keywords, 15% text similarity, all visible
- **Review queue:** suggested rejections with reasons, confirmed by a person
- **Hiring pipeline:** drag candidates from New to Hired, with notes, ratings and email drafts
- **Fairness built in:** blind screening, and experience is shown but never scored
- **Two apps:** a Next.js web app on Vercel and a Python Streamlit dashboard over 4,700 demo resumes

`Python` `scikit-learn` `pandas` `Streamlit` `Next.js` `React` `TypeScript` `Vercel` `GitHub Actions`

## More projects

### [Loyalock: attack, detect and stop threats to a loyalty program](https://github.com/Mohit1473/loyalock)

A self-contained security lab around FreshCart, a fictional supermarket with 1,000 fake
loyalty members. The same attack is run against a deliberately vulnerable build and a
hardened one, while a separate SOC console watches every login and query.

- **Three real-world scenarios:** bulk member data theft (SQL injection), account takeover and points theft
- **Live containment:** block a session, lock an account or freeze all redemptions mid-attack
- **Separated like a real company:** the shop, the SOC console and the lab controller are kept apart
- **Everything is evidence:** structured security events, exportable for SIEM tools

`Python` `Flask` `SQLite` `OWASP` `Incident response` `Security logging`

## Tech I use

| Area | Tools |
|---|---|
| Languages | Python, TypeScript, JavaScript, SQL |
| AI and LLMs | Tool-calling agents, Groq, Gemini, prompt-injection defences, evaluation |
| Data and ML | pandas, scikit-learn, Fairlearn, TF-IDF, NumPy |
| Web | Next.js, React, Flask, Streamlit, HTML, CSS |
| Security | OWASP Top 10, secure coding, access control, security logging, incident response |
| Tools | Git, GitHub Actions, VS Code, Vercel, Render |
