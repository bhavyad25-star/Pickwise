# PickWise
### AI-Powered Decision Intelligence Platform

Making everyday decisions smarter with AI and personalized recommendations.

**Project Status: Work in Progress — Currently Under Development**

## About

PickWise is an AI-powered decision-making platform that helps users compare different options and make informed choices based on their personal preferences.

It combines AI-generated recommendations with a weighted scoring system called the **Decision Index** to evaluate choices across multiple categories.

## Features

- **Multi-Category Support:** Movies, Sports, Vacations and Food.
- **Personalized Preferences:** Interactive sliders to configure individual preferences.
- **AI Recommendations:** Uses Groq API to generate personalized suggestions.
- **Custom Option Analysis:** Add your own choices for AI-powered evaluation.
- **Decision Index:** Weighted scoring system to calculate compatibility scores.
- **Dynamic Evaluation:** Different evaluation criteria and weights for each category.

## Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Vite | Development environment |
| Tailwind CSS | Styling |
| Node.js | Backend runtime |
| Express.js | REST API |
| Groq API | AI-powered recommendations |
| JavaScript | Application logic |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/bhavyad25-star/Pickwise.git
cd Pickwise
```

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
GROQ_API_KEY=your_groq_api_key
PORT=5000
```

Start the backend:

```bash
node server.js
```

### 3. Setup Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL provided by Vite, usually:

`http://localhost:5173`

## How It Works

1. Select a category.
2. Configure preferences using interactive sliders.
3. Request AI recommendations or enter custom options.
4. Groq processes the preferences and generates structured responses.
5. The Decision Index calculates a weighted compatibility score.
6. View results and compare different options.

## Decision Index

PickWise uses a weighted scoring approach:

**Decision Index = Σ (Score × Weight)**

This allows different evaluation criteria to contribute according to their importance.

## Current Development Status

PickWise is still a work in progress.

Current development focuses on:

- Improving AI recommendation accuracy.
- Refining the Decision Index algorithm.
- Enhancing the user interface.
- Improving backend reliability and error handling.
- Expanding category-specific evaluation metrics.

Additional features and improvements will be introduced as development progresses.

## Future Plans

- User accounts and saved preferences.
- Decision history and comparison dashboards.
- Advanced recommendation algorithms.
- Explainable AI insights.
- Database integration.
- Personalized recommendations based on user feedback.

## Author

**Bhavya Dhingra**

Student Developer | AI & Full-Stack Development

---

*PickWise — Making every decision a smarter one.*
