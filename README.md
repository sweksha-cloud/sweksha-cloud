## Hi, I'm Sweksha 👋

Computer Science student at SJSU. I work across **AI/ML and software engineering**, from training models to shipping full-stack apps, and often combining the two.

<!-- TODO: one or two lines about what you're focused on right now, e.g. "Currently building ... / learning ..." -->

**Open to winter/spring/summer internship roles!**

[Email](mailto:sweksha.shaw@sjsu.edu) · [LinkedIn](https://www.linkedin.com/in/sweksha-shaw/)

---

### Tech

- **Languages:** Python, TypeScript, JavaScript, Java, SQL
- **Backend:** FastAPI, Fastify, Socket.IO, Java Servlets, PostgreSQL, MySQL
- **Frontend:** React, Next.js, Vite, Tailwind, htmx, JavaFX
- **ML / data:** PyTorch, scikit-learn, imbalanced-learn, pandas, NumPy, SciPy, Streamlit
- **Cloud & DevOps:** AWS Lambda + EventBridge, Google Cloud, Docker, GitHub Actions, Vercel, Render

---

### Research

#### [LLM Council Forecasting](https://sweksha-cloud.github.io/llm-council-forecasting/)
*Advised by Prof. Bill Andreopoulos, San José State University*

Can a group of LLMs that debate and then let a chair decide predict real-world events better than simply averaging their guesses? I tested this with five small open models on 1,039 resolved Polymarket and Kalshi questions, with every comparison pre-registered before the forecasts existed.

The answer is no. None of 13 council setups beat the plain average: not a chair that reads the arguments, not a round of debate, not a 70B chair. Nine did measurably worse. Debate made the models agree more without making them more accurate, and all of them trail the market by a wide margin. I'm now writing it up as a paper and working toward publishing it.

**Links:** [Project site](https://sweksha-cloud.github.io/llm-council-forecasting/) · [Dashboard](https://sweksha-cloud.github.io/llm-council-forecasting/dashboard/) · [Report](https://sweksha-cloud.github.io/llm-council-forecasting/report.pdf)

**Stack:** Python, Ollama, pandas, NumPy, bootstrap statistics, GitHub Actions + Pages

---

### Featured projects

#### [alert-triage](https://github.com/sweksha-cloud/alert-triage)
Works out which vulnerable-dependency alerts really affect your code and shows the lines that prove it. One agent reads the advisory, one follows the code, and a third tries to prove any "not affected" verdict wrong.

**Links:** [Code](https://github.com/sweksha-cloud/alert-triage) · [Results](https://github.com/sweksha-cloud/alert-triage#how-well-it-does) · [Failure drills](https://github.com/sweksha-cloud/alert-triage#breaking-it-on-purpose)

**Stack:** Python, Claude, MCP, Postgres, Docker, Kubernetes, Terraform, Prometheus + Grafana, GitHub Actions

#### [Job Applier](https://github.com/sweksha-cloud/job-applier)
Finds internships and fills out the real application forms. Written answers come from my own notes, and every claim needs a quote that code can find. Good matches go out on their own, and anything it isn't sure about waits for me.

**Links:** [Code](https://github.com/sweksha-cloud/job-applier) · [Results](https://github.com/sweksha-cloud/job-applier#how-well-it-does)

**Stack:** Python, Claude, Playwright, SQLite full-text search, GitHub Actions

#### [ToDue Relay](https://github.com/sweksha-cloud/todue-relay)
Finds deadlines and action items (like RSVPs) in Gmail with Gemini and syncs the confident ones to Google Calendar.

**Links:** [Demo video](https://github.com/user-attachments/assets/34ffe00e-8635-4228-a489-f0d7f87ef30e) · [Code](https://github.com/sweksha-cloud/todue-relay)

**Stack:** Python, FastAPI, Neon Postgres, Gemini, AWS Lambda + EventBridge, GitHub Actions

<a href="https://github.com/sweksha-cloud/todue-relay#demo"><img src="https://github.com/sweksha-cloud/todue-relay/raw/main/docs/todue-demo.gif" alt="ToDue Relay demo" width="500"></a>

#### [Arbiter](https://github.com/sweksha-cloud/arbiter)
Group restaurant picker: everyone sets preferences privately, then swipes Tinder-style until the group matches.

**Links:** [Live app](https://arbiter-topaz.vercel.app) · [Code](https://github.com/sweksha-cloud/arbiter)

**Stack:** Next.js, Fastify + Socket.IO, Postgres, Docker on Google Cloud, CI/CD with zero-downtime deploys

<a href="https://github.com/sweksha-cloud/arbiter"><img src="https://github.com/sweksha-cloud/arbiter/raw/main/docs/arbiter-final-round.webp" alt="Arbiter demo: two friends swipe, match, and agree on a pick" width="340"></a>

#### [TaskMatch](https://github.com/SultanAlzoghaibi/work-match) (CalHacks)
Menu-bar app that notices what you're working on and matches you, live, with someone doing the same thing. Activity is summarized on-device by Llama 3.2, so only a one-line summary leaves your laptop.

**Links:** [Demo](https://devpost.com/software/taskmatch-5q8uon) · [Try it](https://taskmatch-site.vercel.app/) · [Code](https://github.com/SultanAlzoghaibi/work-match)

**Stack:** Tauri (Rust), local Llama 3.2, Chrome extension, FastAPI, Supabase

---

### AI / ML

| Project | What it does | Stack |
|---|---|---|
| [FairLens](https://github.com/sweksha-cloud/Fairlens-a) | **Made for the Responsible Computing Club at SJSU.** Checks a dataset for bias before any model is trained: flags rare groups and outcome gaps between groups (χ² test plus effect size), and explains each finding in plain English. [Try it](https://fairlens-a.vercel.app) · [▶ Demo](https://github.com/sweksha-cloud/Fairlens-a#demo)<br><a href="https://github.com/sweksha-cloud/Fairlens-a#demo"><img src="https://github.com/sweksha-cloud/Fairlens-a/raw/main/docs/fairlens-demo.webp" alt="FairLens demo: checking the Adult census data for bias" width="440"></a> | FastAPI, pandas, SciPy, React + Vite, Vercel |
| [Financial Transaction Fraud Detection](https://github.com/AI4ALLteam16a/financial-transaction-fraud-detection) (AI4ALL) | Compared Logistic Regression, SVM, and Random Forest on 13M+ highly imbalanced transactions. Random Forest won with 0.919 ROC-AUC | Python, scikit-learn, imbalanced-learn, pandas, Streamlit |
| [Image Denoising with Autoencoders](https://github.com/AdityaHegde712/Denoising-Autoencoders) | Deep-learning autoencoders that remove Gaussian and non-Gaussian image noise. Presented to an AI/ML faculty panel and won 🏆 **2nd best project** | Python, PyTorch, torchvision |

### Other projects

| Project | What it does | Stack | Links |
|---|---|---|---|
| [Arcade: Blackjack & Snake](https://github.com/sweksha-cloud/BlackJack-Snake-Arcade) | Snake and blackjack arcade with save states, file I/O, and password encryption | Java, JavaFX | |
| [OFS Grocery Delivery System](https://github.com/cuzethan/team4cs160) (CS 160) | Grocery delivery app built over weekly scrum sprints on a 6-person team. Shoppers order and pay with Stripe, managers handle inventory, restocking and sales reports, and simulated delivery robots follow real road routes, falling back to straight lines if routing is down | TypeScript, React, Express, PostgreSQL, Stripe, Valhalla (OpenStreetMap), Docker Compose | |
| [URL Malware Detector](https://github.com/aidan-marra/Cyber-Hacks) (CyberHacks) | Scans a URL for phishing and malware red flags and gives it a risk score. 🏅 Honorable Mention | Java 17, JavaFX, jsoup, Maven | |
| [UniRide](https://github.com/sweksha-cloud/UniRide) | University carpooling app: drivers schedule rides, passengers book them | Java Servlets, MySQL, Tomcat, Docker on Render | [Try it](https://uniride-hkid.onrender.com/home) (free hosting, may take a minute to wake up) |
| [FindMeFood](https://github.com/enamacahiya/spartup-hackathon) (SpartUp) | Food finder for dietary needs, built with Bolt.new | React, TypeScript, Vite | [Try it](https://sensational-tartufo-a4ff7b.netlify.app/) |
| [Online Grocery Shopping System](https://github.com/toeyldev/oop-ecommerce-system) | Console e-commerce app with customers, sellers, carts, orders, and returns, built around OOP design (CS151) | Java | |
