🧠 Intelligent Candidate Discovery & AI Ranking System

An AI-powered candidate ranking engine that processes large-scale applicant data (100,000+ records) and intelligently scores, ranks, and exports the most suitable candidates based on skill relevance, experience, and behavioral attributes.

🚀 Project Overview

This project simulates a real-world recruitment intelligence system similar to those used in platforms like LinkedIn, Naukri, and internal HR analytics tools.

It takes raw candidate data in JSONL format, applies feature engineering, computes multi-factor scoring, and generates a ranked list of candidates optimized for hiring decisions.

🎯 Key Features
📦 Large-scale data processing (100,000+ candidates)
🧠 Multi-factor scoring engine
Skill score
Experience score
Behavioral score
Final weighted ranking score
📊 Automated candidate ranking
💾 CSV output generation for recruiters
⚡ Optimized pipeline for fast processing
🧩 Modular and extensible architecture
🏗️ System Architecture
Raw Dataset (JSONL)
        ↓
Data Loader
        ↓
Feature Engineering
   ├── Skill Scoring
   ├── Experience Scoring
   └── Behavior Scoring
        ↓
Weighted Scoring Engine
        ↓
Sorting & Ranking Module
        ↓
Output Generator (CSV)
📂 Project Structure
ai-candidate-ranking/
│
├── data/
│   └── candidates.jsonl
│
├── src/
│   ├── ranker.py
│   ├── feature_engineering.py
│   ├── scorer.py
│   └── utils.py
│
├── output/
│   └── ranked_candidates.csv
│
├── requirements.txt
└── README.md
⚙️ How It Works
Loads candidate dataset from .jsonl file
Extracts and normalizes features:
Skills match score
Years of experience score
Behavioral indicators
Computes a weighted total score
Sorts candidates in descending order
Exports final ranked list as CSV
📊 Output Example
Rank	Candidate ID	Skill Score	Experience	Behavior	Total Score
1	C10291	0.92	0.88	0.85	0.90
2	C55021	0.89	0.90	0.80	0.87
🧠 Tech Stack
Python 🐍
Pandas
JSONL Processing
NumPy
Custom Scoring Algorithms
📈 Results
Successfully processed 100,000+ candidates
Achieved fast and scalable ranking pipeline
Generated structured recruiter-ready output
Demonstrates real-world AI recruitment logic
🔮 Future Improvements
🔥 AI-based semantic skill matching using embeddings
🌐 FastAPI backend for real-time ranking API
📊 Dashboard for recruiter visualization
🤖 Job-description-based candidate matching
☁️ Cloud deployment (AWS / Render / Azure)
👨‍💻 Author

Shravani Paigude
AI Candidate Ranking System Project
Data & AI Challenge Submission
