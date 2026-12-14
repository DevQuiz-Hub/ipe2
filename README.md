# quiz-ipe2 🧠

Interactive self-assessment test engine for IPE II (Itinerario Personal para la Empleabilidad II / Personal Itinerary for Employability II in Vocational Education).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the DevQuiz-Hub ecosystem.

## 📚 Core Topics Covered

* **Tema 1 — Los procesos selectivos de empleo: estrategias para la inserción laboral:**
  * Job search channels, vocational education networking, and professional/social platforms: SEPE employment portal, Fundae subsidized training, FP Conecta, LinkedIn (including endorsements and professional profile photo guidelines), Xing, and X hashtags.
  * AI in recruitment and selection processes: AI-driven Applicant Tracking Systems (ATS), automated AI video interviews (body language, tone of voice, facial expression, sentiment analysis), social media sentiment analysis, and ethical/privacy challenges alongside GDPR/LOPDGDD and online privacy practices.
  * Job offer analysis and selection, organizational culture evaluation (Glassdoor, Indeed, Comparably, LinkedIn, and examples such as Netflix's "Freedom and Responsibility" culture), competency-based selection (assessment centers, behavioral vs. situational interviews, STAR method), interview phases, 24-hour follow-up emails, and CV tailoring.
  * European mobility and Europass instruments: free movement within the EU, high-demand sectors (ICT hubs such as Berlin, Dublin, and Amsterdam; healthcare/life sciences in Germany, the UK, and the Netherlands), Europass Language Passport (CEFR / MCER), Certificate Supplement for non-university qualifications, and Europass Mobility.
* **Tema 2 — Competencias personales, sociales y emocionales: estrategias para la mejora de la empleabilidad:**
  * Soft skills vs. technical skills and core domains: personal competencies (self-confidence, adaptability, responsibility, time management), emotional competencies (emotional intelligence, empathy, resilience, stress management), assertiveness vs. passive/aggressive behavior, and value-aligned decision-making.
  * Emotional awareness and regulation tools (emotion journal, self-reflection, deep breathing, meditation/mindfulness, reflective pause), active listening (paraphrasing, eliminating distractions, body language), and assertive communication techniques ("I" statements, broken record / assertive repetition, postponement technique, and collaborative boundary-setting).
  * Effective content preparation and presentation (planning, design, and organization), professional oral expression (avoiding unnecessary jargon), non-verbal communication (kinesics, facial expressions, eye contact, proxemics, appearance, and verbal/non-verbal consistency), and delegation.
  * Teamwork stages (forming, storming, norming, performing, adjourning), the 5Cs of teamwork (communication, coordination, confianza/trust, commitment, collaboration), collaborative tools (project management tools such as Trello, Asana, Monday.com), peer review, and time management/prioritization methods (Eisenhower matrix, ABCDE method, Pomodoro technique, two-minute rule, Gantt charts, critical path, analogous estimation, Delphi technique).
* **Tema 3 — Las habilidades emprendedoras: modernización y sostenibilidad del sector productivo:**
  * Productive sector modernization (digitalization, advanced technologies, agile methodologies), ESG criteria, creativity vs. innovation (divergent thinking, applied creativity, viability, organizational vs. incremental/disruptive innovation), intrapreneurship, and innovation in Vocational Education.
  * Entrepreneurial methodologies and tools: Design Thinking (empathize, define, ideate, prototype, test), Lean Startup (build-measure-learn), Scrum (sprints, iterative feedback), brainstorming, Business Model Canvas, financial management (budgets, cash flow, funding), entrepreneurial self-analysis (including SMART goals), and competence development strategies.
  * Collaborative innovation (iterative feedback, diversity of perspectives), digital competence in business (IoT and smart factories, cloud/subscription/platform business models such as Uber and Airbnb, collaborative platforms such as Slack, Trello, GitHub, and predictive analytics in digital marketing), and the 2030 Agenda / 17 SDGs (including sector-relevant SDGs for ICT, Electricity & Electronics, and Energy & Water)[cite: 6].

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `ipe2.json`: Holds the structured question schema (`settings`, `questions` with `single_choice` format, explanatory justifications, and `meta` tags)[cite: 6].
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management.
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables.

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-ipe2/
