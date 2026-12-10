# Mohammad Hamayel

I'm a software engineer focused on system architecture and backend engineering: designing data models, APIs and the rules that keep systems consistent, in Python, TypeScript and PostgreSQL. I also work on applied machine learning and LLM fine-tuning. I'm based in Amman, Jordan, and finishing my BSc in February 2027.

## Projects

### [tool-call-agent](https://github.com/mohammadhamayel23/tool-call-agent)

Started during my internship at Orange Jordan and extended afterwards. Fine-tuned Gemma 4 E2B with LoRA to turn plain-English requests into JSON tool calls for a Java backend. The model picks one of three tools or declines, and on 60 held-out prompts it gave valid JSON every time and the exact right call 59 times. The README shows the one miss and the limits.

### [tool-call-agent-ui](https://github.com/mohammadhamayel23/tool-call-agent-ui)

React and TypeScript chat app for the agent above. It shows each JSON tool call with validity checks and an argument table, using a typed parser for untrusted model output. 18 Vitest tests, and CI that deploys to GitHub Pages and Vercel. It runs in mock mode until the model is served. [Live demo](https://mohammadhamayel23.github.io/tool-call-agent-ui)

### [telecom-churn-prediction](https://github.com/mohammadhamayel23/telecom-churn-prediction)

Churn model on the IBM Telco dataset (7,043 customers) with a leakage-safe pipeline. A tuned LightGBM scores PR-AUC 0.665 against 0.634 for logistic regression on 1,409 test customers, a small gain I report with its interval. It also ranks retention offers by expected value, runs a labeled Monte Carlo campaign simulation, and serves results through a FastAPI service and a Streamlit dashboard. It runs in Docker, with tests in GitHub Actions, MLflow tracking and Pandera data checks.

### DentalFlow (private repo)

Bilingual English/Arabic patient records and billing platform for dental clinics on Supabase (PostgreSQL). I designed the data model, with role-based access, double-booking rules and fee checks enforced in the database, insurance billing with partial approvals and yearly limits, and an interactive 3D tooth chart in three.js.

## Tools

Python, pandas, NumPy, SQL, scikit-learn, LightGBM, SHAP, PyTorch, FastAPI, Streamlit, Docker, GitHub Actions, MLflow, TypeScript, React, JavaScript, Vite, Vitest, Supabase (PostgreSQL), three.js, Java, Git.

## Contact

[LinkedIn](https://linkedin.com/in/mohammad-hamayel-479743403)
