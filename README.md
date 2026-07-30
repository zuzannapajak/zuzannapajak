# Hi, I'm Zuzanna Pająk 👋

I work at the intersection of software engineering and machine learning, building reliable, user-oriented and data-driven systems. My projects combine full-stack development, workflow automation, cloud technologies and applied AI.

I focus on projects that connect software engineering with real-world impact, including developer tools, educational platforms, healthcare-oriented machine learning, LLM evaluation workflows, decision-support systems and intelligent automation.

## What I work on
* Full-stack web applications with React, Next.js, TypeScript, Prisma and Supabase
* Developer tools and workflow automation using n8n, JavaScript and external APIs
* Machine learning pipelines for classification, risk prediction and data analysis
* LLM evaluation and optimization workflows
* Backend services, APIs, workers and data processing tools
* Applied AI systems focused on usability, reliability, explainability and measurable outcomes
* User interfaces for AV and control systems

## Featured projects

### Community PR Guardian

An explainable, rule-based workflow for automating the initial triage of public GitHub pull requests while keeping final decisions under human control.

**Technologies:** n8n Cloud, JavaScript, GitHub REST API, HTTP APIs, HTML, Git and GitHub
**Focus:** developer tooling, workflow automation, pull request analysis, security-aware checks, explainable scoring and human-in-the-loop review

The workflow retrieves pull request metadata and changed files through the GitHub API, then performs deterministic checks covering contribution quality, test and documentation changes, pull request scope and selected security indicators.

Each finding includes supporting evidence and a defined score deduction. Based on blockers and the final score, the contribution is routed to one of three outcomes:

✅ Ready for Review
🟡 Manual Review Recommended
❌ Changes Required

The system is designed to support reviewers rather than replace them. It does not automatically approve, reject, merge or modify pull requests.

<p align="center"> <img src="https://raw.githubusercontent.com/zuzannapajak/community-pr-guardian-demo/main/screenshots/workflow-overview.png" width="100%" alt="Community PR Guardian n8n workflow overview" /> </p>

<p align="center"> <img src="https://raw.githubusercontent.com/zuzannapajak/community-pr-guardian-demo/main/screenshots/ready-for-review.png" width="32%" alt="Community PR Guardian Ready for Review result" /> <img src="https://raw.githubusercontent.com/zuzannapajak/community-pr-guardian-demo/main/screenshots/manual-review.png" width="32%" alt="Community PR Guardian Manual Review Recommended result" /> <img src="https://raw.githubusercontent.com/zuzannapajak/community-pr-guardian-demo/main/screenshots/changes-required.png" width="32%" alt="Community PR Guardian Changes Required result" /> </p>

See more: [Community PR Guardian repository](https://github.com/zuzannapajak/community-pr-guardian-demo)

### IntegratESG

A full-stack educational platform supporting ESG learning through case studies and interactive scenarios.

**Technologies:** Next.js, React, TypeScript, Prisma, Supabase, Node.js
**Focus:** full-stack development, authentication, curriculum structure, interactive learning flows, multilingual interface and production deployment

The screenshots below show the main platform experience: landing page, course/module structure, interactive learning views and learner-facing educational content.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7aa4c6ab-7cd4-4728-a6ae-8f2325d18522" width="100%" alt="IntegratESG landing page and platform overview" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/71b00428-ce90-4cad-8327-b9e5fa27e175" width="49%" alt="IntegratESG course overview screen" />
  <img src="https://github.com/user-attachments/assets/ad5904d7-4ba6-4318-b13f-c29db5208248" width="49%" alt="IntegratESG module or lesson screen" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1ee9acb2-7405-48d3-b8f5-09bf2ad1e3b6" width="49%" alt="IntegratESG interactive learning interface" />
  <img src="https://github.com/user-attachments/assets/58466f7a-fd25-4b89-9f84-faf38400d8f1" width="49%" alt="IntegratESG educational scenario screen" />
</p>

See more: [IntegratESG e-learning platform](https://integratesg-elearning.it.p.lodz.pl)

---
### Cardiovascular Risk Prediction

A machine learning project for predicting cardiovascular disease risk using ensemble models and dimensionality reduction techniques.

**Technologies:** Python, scikit-learn, XGBoost, Random Forest, AdaBoost, SVM, PCA, UMAP, t-SNE
**Focus:** data preprocessing, model training, model comparison, dimensionality reduction and explainability-oriented analysis

The table below summarizes selected results from model comparison experiments. The project compares different classifiers and ensemble approaches using standard performance metrics.

#### Selected model results

| Embedding | Model                    | Accuracy | Bal. Acc. |    F1 | ROC-AUC |
| --------- | ------------------------ | -------: | --------: | ----: | ------: |
| Baseline  | OOF-Stacking Ensemble    |    0.936 |     0.940 | 0.909 |   0.980 |
| MIX       | OOF Soft Voting Ensemble |    0.936 |     0.928 | 0.905 |   0.963 |
| MIX       | Random Forest            |    0.936 |     0.928 | 0.905 |   0.952 |
| MIX       | OOF-Stacking Ensemble    |    0.919 |     0.916 | 0.884 |   0.957 |
| MIX       | Logistic Regression      |    0.919 |     0.904 | 0.878 |   0.962 |
| Baseline  | XGBoost                  |    0.919 |     0.904 | 0.878 |   0.965 |
| Baseline  | Logistic Regression      |    0.919 |     0.904 | 0.878 |   0.965 |
| Baseline  | SVM                      |    0.903 |     0.892 | 0.857 |   0.949 |
| MIX       | Naive Bayes              |    0.903 |     0.892 | 0.857 |   0.951 |
| Baseline  | Random Forest            |    0.903 |     0.880 | 0.850 |   0.985 |

The visual outputs below present selected experiment views and model-analysis results from the cardiovascular risk prediction workflow.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6a3a3e2c-cfb9-4e34-8e54-b255c2fe9a4c" width="32%" alt="Cardiovascular risk prediction experiment screenshot" />
  <img src="https://github.com/user-attachments/assets/386eda83-a9ec-4ea2-9306-c91b01744c69" width="64%" alt="Cardiovascular risk prediction visualization" />
</p>

See more: [Cardiovascular Disease Risk Prediction using Machine Learning](https://github.com/zuzannapajak/cardio-risk-prediction)

---
### Crestron / AV Control Interfaces

Winner of the international competition **The Crestron Construct UI Design**. More info: [Crestron Construct UI Design Winner](https://www.crestron.com/News/Blog/August-2025/The-Crestron-Construct-UI-Design-Winner)

HTML5 and Crestron CH5 interfaces for audiovisual room control systems.

**Technologies:** HTML5, Crestron CH5, UI design, AV control systems
**Focus:** user interfaces for technical environments, control panels and real-world AV system workflows

The screenshots below show selected control interface views designed for AV room operation, including visual layouts for technical control panels and real-world audiovisual workflows.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9b01a251-9d3e-41ea-818c-7876b2c48eb3" width="32%" alt="Crestron AV control interface screen 1" />
  <img src="https://github.com/user-attachments/assets/578f0f1f-1602-40e7-8414-38d179c6372e" width="32%" alt="Crestron AV control interface screen 2" />
  <img src="https://github.com/user-attachments/assets/f0d96a4e-d04f-44b6-96c6-308ad9e4c0fe" width="32%" alt="Crestron AV control interface screen 3" />
</p>

Related project document: [Project Acceptance Document](https://github.com/user-attachments/files/28437455/gliwice.pdf)

---
### Explainable Medical Decision Support

A human-centered AI decision-support prototype focused on medical risk prediction, explainable outputs and alternative scenarios.

**Technologies:** Python, Jupyter Notebook, machine learning, data analysis
**Focus:** decision-support systems, explainable AI, healthcare-oriented ML and user-centered design

The screenshot below presents the decision-support concept, combining medical risk prediction with a more interpretable and user-centered way of communicating AI-assisted recommendations.

<p align="center">
  <img src="https://github.com/user-attachments/assets/32fb954f-aebb-4719-ae93-f22a958984b8" width="48%" alt="Explainable medical decision-support screen 1" />
  <img src="https://github.com/user-attachments/assets/414702cd-30e5-42ea-86e1-56a5064ebe0d" width="48%" alt="Explainable medical decision-support screen 2"/>  
</p>

[EMDS ML prediction result](https://github.com/user-attachments/files/28438501/EMDS.pdf)

---
### Virtual Assistant in Speech Therapy

An AI-oriented application concept supporting speech therapy through pronunciation practice, progress monitoring and therapist-facing insights.

**Technologies:** speech processing, AI-assisted analysis, application design, data-driven progress tracking  
**Focus:** healthcare AI, speech therapy, patient-centered software, human-computer interaction and interdisciplinary product development

The project explored how digital tools can support speech therapy by helping patients practice selected speech exercises and by providing a structured way to monitor progress over time. It connected technical implementation planning with clinical needs, usability requirements and real-world therapeutic workflows.
<img width="1548" height="792" alt="image" src="https://github.com/user-attachments/assets/567edcae-d74d-4e11-822c-a15613effbaa" />
#### Demo video

<p align="center">
  <a href="https://www.youtube.com/watch?v=R9uY-oj_zwA">
    <img src="https://img.youtube.com/vi/R9uY-oj_zwA/maxresdefault.jpg" width="75%" alt="Logomentor demo video" />
  </a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=R9uY-oj_zwA">
    Watch the Logomentor demo on YouTube
  </a>
</p>

---
### Digital Navigation

A Java desktop application for practicing navigation exercises using a nautical chart.

**Technologies:** Java, JavaFX
**Focus:** desktop application development, interactive drawing tools, geometry, UI logic and user interaction


## Research and academic activity

* Presented research on machine learning-based cardiovascular risk prediction using ensemble models and dimensionality reduction techniques
* Presented work on a virtual assistant for speech therapy
* Presented research on AI awareness and education among students and academic staff
* Awarded 1st prize for the best conference presentation at a national young researchers conference
* Recipient of academic and scientific scholarships and awards
* Participated in technology-focused hackathons and makeathons


## Certifications and courses

* AWS Academy: Security, Compliance, and Governance for AI Solutions
* ECIU: AI and Consumer Behaviour
* Scrum and Leadership, Project Management
* Data Protection
* Fundamentals of Artificial Intelligence
* Algorithms and Data Structures
* CAE English C1 certificate

## Tech stack

* **Languages:** Python, TypeScript, JavaScript, Java, C++, C#
* **Frontend:** React, Next.js, HTML, CSS
* **Backend & Data:** Node.js, Prisma, Supabase, SQL, REST APIs
* **Automation & Developer Tools:** n8n, GitHub REST API, workflow orchestration, Git and GitHub
* **Machine Learning:** scikit-learn, XGBoost, pandas, NumPy, dimensionality reduction, model evaluation
* **Tools & Infrastructure:** VS Code, Docker, Linux basics
* **Other:** Crestron, Q-SYS, AV control systems

## Currently interested in

* Software engineering roles involving full-stack or backend development
* Developer tooling, workflow automation and engineering productivity
* Machine learning and data science projects
* LLM evaluation, AI tooling and intelligent automation
* Cloud-based and distributed systems
* Applied AI in education, healthcare and business processes
