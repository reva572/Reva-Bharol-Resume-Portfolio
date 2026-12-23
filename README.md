# Reva Bharol - Resume & Portfolio

[Live portfolio](https://reva572.github.io/Reva-Bharol-Resume-Portfolio/) · [Résumé (PDF)](./Reva_Bharol_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/reva-b-030734333/) · [Email](mailto:revabharol@gmail.com)

## About me

Hi, I’m Reva Bharol. I’m from Shimla, Himachal Pradesh. I’m in my first semester at Newton School of Technology in Bengaluru, where I started my B.Tech in Computer Science and Engineering (Artificial Intelligence and Machine Learning) in 2026.

I build Python tools and small experiments to understand how AI systems behave. One question I keep coming back to is what an accuracy score leaves out. If a new model fixes one answer and gets another one wrong, its score can stay the same. I built an answer regression checker so I could see exactly which answers changed.

I also like building tools I can run locally. Two of my projects help me turn a plain-English description into a time entry and review uncertain predictions one at a time.

## Skills

- **Programming and data** — Python, SQL basics, SQLite, CSV, JSON and JSONL
- **Web development** — HTML and CSS for web pages, JavaScript for backend development
- **Developer tools** — Command-line interfaces (CLI), macOS Terminal, Git and GitHub
- **AI engineering** — Model evaluation, tool calling, Ollama, Hermes 3 and Streamlit

## Featured projects

### [Timekeeper — Local AI time-tracking agent](https://github.com/reva572/timekeeper-local-agent)

I built Timekeeper for Apple Silicon Macs. I can type “Log 30 minutes on Atlas” in the terminal, set a recurring weekly goal, or ask for a Monday–Sunday report. Hermes 3 runs locally through Ollama and chooses one of three Python tools. SQLite keeps the journal and recent conversation between sessions. Once installed, the agent works offline.

### [Label Review Desk](https://github.com/reva572/label-review-desk)

I built a review queue that puts the least confident classifier predictions first. Reviewers can correct labels, pick up where they left off, and export corrected examples. SQLite stores the queue locally.

## [AI Engineering Portfolio](https://github.com/reva572/ai-engineering-portfolio)

Each of these Python experiments starts with a question I can test.

| Project | Question |
| --- | --- |
| [Retrieval evaluation](https://github.com/reva572/ai-engineering-portfolio/tree/main/retrieval-eval) | Can two search systems get the same hit rate but rank the right document differently? |
| [Answer regression checker](https://github.com/reva572/ai-engineering-portfolio/tree/main/answer-regression) | Which answers changed even though overall accuracy stayed the same? |
| [Train/evaluation split audit](https://github.com/reva572/ai-engineering-portfolio/tree/main/split-audit) | Which evaluation records also appear in training data after text normalization? |
| [Support ticket router](https://github.com/reva572/ai-engineering-portfolio/tree/main/ticket-router) | When should a ticket go to a team, and when should a person review it first? |
| [SMS spam filter](https://github.com/reva572/ai-engineering-portfolio/tree/main/spam-filter) | How can word counts help classify a message and explain the prediction? |
| [Movie recommender](https://github.com/reva572/ai-engineering-portfolio/tree/main/movie-recommender) | Which movie shares the most genres with a favorite, and why? |
| [Café order forecast](https://github.com/reva572/ai-engineering-portfolio/tree/main/cafe-forecast) | How well do yesterday’s orders and last week’s orders predict tomorrow’s demand? |
| [Model selector](https://github.com/reva572/ai-engineering-portfolio/tree/main/model-selector) | Which model meets accuracy and latency requirements at the lowest cost? |
| [Support topic drift monitor](https://github.com/reva572/ai-engineering-portfolio/tree/main/topic-drift) | How much has the mix of incoming questions changed? |
| [Probability calibration check](https://github.com/reva572/ai-engineering-portfolio/tree/main/confidence-calibration) | How often do high-probability predictions come true? |
| [Context budget checker](https://github.com/reva572/ai-engineering-portfolio/tree/main/context-budget) | Which evidence still fits when a model’s input is limited? |
| [Inference batch padding](https://github.com/reva572/ai-engineering-portfolio/tree/main/batch-padding) | How much padding can I save by grouping inputs by token length? |
| [Transcript error audit](https://github.com/reva572/ai-engineering-portfolio/tree/main/transcript-audit) | Which words changed in a speech transcript? |
