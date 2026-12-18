[![Hamza Elhaddaji | Data Science and Big Data master's student. A sensor trace from engine 1 of the PHM08 dataset.](./phm08.svg)](https://github.com/HamzaElhaddaji/AI-Predictive-Maintenance-Agent)

**Aspiring Data Scientist / ML Engineer**

How many false alarms would you accept to catch one more engine failure? I used that trade-off to decide when my turbofan model should raise an alert.

My interests span applied AI, deep learning and data engineering. I’m also learning the software engineering and MLOps behind reproducible training runs and reliable APIs.

<details>
<summary>What’s in the chart?</summary>

The 223 dots come from sensor 11 on a simulated turbofan. Each reading is relative to its group’s mean, with groups defined by rounding the first operating setting to the nearest integer. The line shows an 11-cycle trailing average. Orange marks the final 30 cycles.

[Training data](https://github.com/HamzaElhaddaji/AI-Predictive-Maintenance-Agent/blob/main/data/train.txt) · [Dataset notes](https://github.com/HamzaElhaddaji/AI-Predictive-Maintenance-Agent/blob/main/data/readme.txt)

</details>

## Selected projects

### [AI Predictive Maintenance Agent](https://github.com/HamzaElhaddaji/AI-Predictive-Maintenance-Agent)

I trained a classifier to flag turbofans within 30 cycles of failure. On **44 held-out engines**, it reached **93.3% recall** and **56.3% precision** per cycle. I set the penalty for a missed warning at ten times the cost of a false alarm.

[Evaluation](https://github.com/HamzaElhaddaji/AI-Predictive-Maintenance-Agent#evaluation) · [Test metrics](https://github.com/HamzaElhaddaji/AI-Predictive-Maintenance-Agent/blob/main/models/maintenance.metrics.json)

### [MongoDB Vector Search vs Qdrant](https://github.com/HamzaElhaddaji/mongodb-qdrant-vector-search-rag)

I built the Qdrant side of a team experiment comparing two retrieval systems on the same documents and queries. My part covered indexing, filtered search and benchmark tests.

[Qdrant implementation](https://github.com/HamzaElhaddaji/mongodb-qdrant-vector-search-rag/tree/main/src/vector_rag/qdrant_track) · [My commit](https://github.com/HamzaElhaddaji/mongodb-qdrant-vector-search-rag/commit/7e58ecf54cfc72f8f8264e2f3f5bd839afcd2ab1)

### [Social Ear](https://github.com/HamzaElhaddaji/social-ear)

I built a tool for exploring customer feedback. It groups messages by topic with TF-IDF and K-means, then lets reviewers read the original posts and correct sentiment labels.

[Research protocol](https://github.com/HamzaElhaddaji/social-ear/blob/main/docs/RESEARCH_PROTOCOL.md) · [Run the demo](https://github.com/HamzaElhaddaji/social-ear#quick-start)

## Technical skills

### <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/python/python-original.svg" width="29" height="29" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/cplusplus/cplusplus-original.svg" width="29" height="29" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/java/java-original.svg" width="29" height="29" alt=""> &nbsp; Programming

Python · SQL · C · C++ · Java

### <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/tensorflow/tensorflow-original.svg" width="29" height="29" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/scikitlearn/scikitlearn-original.svg" width="29" height="29" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/pandas/pandas-original.svg" width="29" height="29" alt=""> &nbsp; ML &amp; data

TensorFlow · Keras · scikit-learn · XGBoost · pandas · NumPy  
Feature engineering · Statistics

### <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/fastapi/fastapi-original.svg" width="29" height="29" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/postgresql/postgresql-original.svg" width="29" height="29" alt="">&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/docker/docker-original.svg" width="29" height="29" alt=""> &nbsp; Engineering

**Backend** &nbsp; FastAPI · NestJS · REST APIs · PostgreSQL  
**Frontend** &nbsp; React · Vue.js  
**Streaming** &nbsp; Kafka · Flink  
**MLOps & delivery** &nbsp; Git · Docker · CI/CD · MLflow

## On GitHub

In [Penguin Code Governance #7](https://github.com/Maaskk/penguin-code-governance/pull/7), I worked on offline copies of the CPE dictionary so reviewers could check whether a security advisory applied to a particular dependency version.

<sub>Primary language by public project · December 2026 · excludes forks and this profile</sub>

[**Python** 3](https://github.com/HamzaElhaddaji?tab=repositories&type=source&language=python) &nbsp; [**Java** 1](https://github.com/HamzaElhaddaji?tab=repositories&type=source&language=java) &nbsp; [**C** 1](https://github.com/HamzaElhaddaji?tab=repositories&type=source&language=c) &nbsp; · &nbsp; [Contributions](https://github.com/HamzaElhaddaji#js-contribution-activity-description)

## Get in touch

If you’re experimenting with the same data, [send me a question on GitHub](https://github.com/HamzaElhaddaji/HamzaElhaddaji/issues). I’d like to compare approaches.

<!-- PUBLIC_EMAIL_PLACEHOLDER: Add a public contact address here when available. -->
