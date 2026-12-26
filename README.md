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

### [MyWay: plan a trip around Australia, day by day](https://github.com/Mohit1473/myway) · [Live demo](https://myway-z5kt.onrender.com)

![MyWay home page](https://raw.githubusercontent.com/Mohit1473/myway/main/docs/screenshots/web-home.png)

MyWay turns your dates, budget and interests into a full Australian trip. Every day is dated
and timed, with places to see, prices, hotels and the weather, and the finished plan
downloads as a printable PDF.

- **Real day-by-day plans:** travel times, must-see places and ticket prices for 12 destinations
- **Budget that adapts:** the slider follows the trip length, starting city and Budget, Comfort or Luxury stay
- **Save and share:** send any trip as a link, stored in an online SQLite database
- **Live weather:** a daily forecast for trips in the next 16 days
- **Tested on every push:** 28 automated tests and security scans, then an automatic deploy

`JavaScript` `HTML` `CSS` `Python` `FastAPI` `SQLite` `Turso` `Render` `GitHub Actions`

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
| Web | Next.js, React, FastAPI, Flask, Streamlit, HTML, CSS |
| Security | OWASP Top 10, secure coding, access control, security logging, incident response |
| Tools | Git, GitHub Actions, VS Code, Vercel, Render |
