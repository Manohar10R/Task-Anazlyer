🎯 Smart Task Analyzer
<div align="center">



A smart and adaptive engine that helps you decide which tasks deserve your attention first.

🚀 Live Demo
 • ✨ Highlights
 • 🧠 How It Works
 • 📚 API Reference
 • ⚙ Setup Guide

</div>
🎬 Live Demo

🌐 Try it here:
https://smarttaskanalyzer.up.railway.app/

<div align="center"> <img src="docs/Screenshot 2025-11-28 001640.png" width="100%" alt="Demo Screenshot">

<i>Easily add tasks, choose a strategy, and get AI-style prioritization suggestions.</i>

</div>
✨ Features
<table> <tr> <td width="50%">
🔧 Backend Strengths

Robust REST API powered by Django REST Framework

Four dynamic scoring strategies

Detects loops in dependency chains

Rigorous input validation

Detailed score justification per task

Handles tricky edge cases gracefully

</td> <td width="50%">
🎨 Frontend Highlights

Clean, modern dark UI

Toggle between Form and JSON input modes

Interactive importance slider

Priority color indicators

Popup showing top recommended tasks

Priority distribution visualization

</td> </tr> </table>
🧠 How the Algorithm Works

The system uses a weighted scoring mechanism combining urgency, importance, effort, and dependencies.

┌───────────────────────────────────────────────────────────────┐
│                         SCORE MODEL                           │
├───────────────────────────────────────────────────────────────┤
│   Final Score = (Urgency × W₁)                                │
│                   + (Importance × W₂)                         │
│                   + (Effort × W₃)                             │
│                   + (Dependency Impact × W₄)                  │
│                                                               │
│   All weights add up to 100%                                  │
└───────────────────────────────────────────────────────────────┘

🔥 Urgency Logic
Overdue tasks:     100 + (5 × days overdue), capped at 150  
Due today:         100  
Due tomorrow:       90  
Due within 3 days:  80–85  
Due in 1 week:      70–80  
Due in 2 weeks:     50–70  
Due in a month:     30–50  
No due date:        20  

⚡ Effort Scoring (Quick-Win Detector)
< 30 mins:   100  
< 1 hour:     95  
1–2 hours:  70–90  
2–4 hours:  50–70  
4–8 hours:  30–50  
> 8 hours:   10–30  

🔗 Dependency Impact
Blocks 0 tasks:  40  
Blocks 1 task:   70  
Blocks 2–3:      85  
Blocks 4+:      100 (critical route)  

🚀 Quick Start
Option A — Deploy on Railway (Recommended)

Log in via GitHub on Railway

Create a New Project → Deploy from GitHub

Choose this repository

Railway auto-configures your Django deployment

Your live URL will be ready in seconds

Optional Environment Variables

SECRET_KEY=super-secret-key
DEBUG=False

Option B — Local Setup
# Clone repo
git clone https://github.com/YOUR_USERNAME/task-analyzer.git
cd task-analyzer

# Backend setup
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# Frontend
cd ../frontend
python -m http.server 3000   # or just open index.html


Open:
http://localhost:3000

📚 API Documentation
Base URLs
Production: https://your-app.railway.app/api  
Local:      http://localhost:8000/api  

📌 POST /api/tasks/analyze/

Returns processed tasks with scores, warnings, weight usage, and dependencies.

Sample Request

{
  "tasks": [
    {
      "id": "task_1",
      "title": "Fix login bug",
      "due_date": "2025-01-15",
      "estimated_hours": 3,
      "importance": 8,
      "dependencies": []
    }
  ],
  "strategy": "smart_balance"
}


Sample Response

{
  "tasks": [...],
  "total_count": 5,
  "strategy": "smart_balance",
  "weights": { "urgency": 30, "importance": 35, "effort": 15, "dependency": 20 },
  "circular_dependencies": [],
  "priority_distribution": { "high": 2, "medium": 2, "low": 1 }
}

📌 POST /api/tasks/suggest/

Produces the top N recommendations.

Request

{
  "tasks": [...],
  "strategy": "smart_balance",
  "count": 3
}


Response

{
  "suggestions": [
    {
      "rank": 1,
      "task": {...},
      "recommendation_reason": "High urgency + blocks other tasks",
      "actionable_insight": "Finish this soon to unblock dependent tasks"
    }
  ]
}

🧪 Testing
cd backend
python manage.py test tasks -v 2


Covers:

⬤ Urgency scoring

⬤ Effort curve

⬤ Importance factor

⬤ Dependency loop detection

⬤ Input rules

⬤ Edge-case protection

🎨 Design Principles
Decision	Why it Matters
Multi-factor engine	Real tasks aren’t one-dimensional
Four scoring strategies	Gives flexibility for different workloads
Client-side state	Simpler, faster UI; DB optional
Detect cyclic dependencies	Prevent stale/blocked task cycles
Score cap at 100	Helps interpret priority ranges intuitively
🔮 Planned Enhancements

Eisenhower Matrix view

Weekend & holiday-aware scheduling

AI/ML-based personal prioritization

Full DB task storage

Multi-user team workspace

Calendar integration (ICS export)

👤 Done by: Manohar Reddy M

Built with: Python + Django + JavaScript

<div align="center">
</div>