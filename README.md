# AI Investment Research Agent

An AI-powered investment research assistant that analyzes a company using live financial data and recent news, then generates an investment recommendation with reasoning using a Large Language Model (LLM).
---

## Overview

The AI Investment Research Agent allows users to enter a company name (e.g., Apple, Microsoft, Tesla) and receive an AI-generated investment recommendation.

The application gathers financial metrics, recent news, and market information before using an LLM to evaluate whether the company is a good investment.

The final report includes:

- Investment Recommendation (Invest / Pass)
- Confidence Score
- Financial Highlights
- Recent News Summary
- Strengths
- Risks
- Final Investment Verdict

---

## Features

- Live financial data using Yahoo Finance
- Latest company news using NewsAPI
- AI-powered investment analysis
- Company name to stock symbol mapping
- REST API backend using Next.js
- Modular architecture
- Easy to extend with LangChain/LangGraph

---

## Tech Stack

### Frontend
- Next.js
- React
- Tailwind CSS

### Backend
- Next.js API Routes
- TypeScript

### AI
- OpenAI GPT-4o-mini

### APIs
- Yahoo Finance API
- NewsAPI

### Libraries
- Axios
- OpenAI SDK
- yahoo-finance2

---

## Project Structure

```
src
│
├── app
│   └── api
│       └── analyze
│           └── route.ts
│
├── lib
│   ├── finance.ts
│   ├── news.ts
│   ├── llm.ts
│   ├── companyResolver.ts
│   └── agent.ts
│
├── types
│   └── report.ts
│
└── utils
    └── helpers.ts
```

---

## How to Run

### Clone Repository

```bash
git clone <repository-url>
```

### Install Dependencies

```bash
npm install
```

### Create Environment Variables

Create a file named:

```
.env.local
```

Add:

```env
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
NEWS_API_KEY=YOUR_NEWSAPI_KEY
```

### Start Development Server

```bash
npm run dev
```

Application will run at:

```
http://localhost:3000
```

---

## API Endpoint

### POST

```
/api/analyze
```

### Request

```json
{
    "company":"Apple"
}
```

### Sample Response

```json
{
    "company":"Apple",
    "symbol":"AAPL",
    "recommendation":"INVEST",
    "confidence":86,
    "strengths":[
        "Strong revenue growth",
        "Excellent cash reserves"
    ],
    "risks":[
        "High valuation",
        "Regulatory pressure"
    ],
    "summary":"Apple remains financially strong with sustainable long-term growth potential."
}
```

---

## Architecture

```
User

↓

API Route

↓

Company Resolver

↓

Yahoo Finance API

↓

News API

↓

LLM (OpenAI)

↓

Investment Report

↓

JSON Response
```

---

## Workflow

1. User enters a company name.
2. Company name is converted into a stock symbol.
3. Financial data is fetched from Yahoo Finance.
4. Latest company news is fetched.
5. The collected information is sent to the LLM.
6. The LLM evaluates financial health and recent developments.
7. A structured investment report is returned.

---

## Key Design Decisions

- Modular architecture for scalability.
- Separate services for finance, news, and AI.
- TypeScript used for type safety.
- Live APIs used instead of static datasets.
- REST API design for future frontend/mobile integration.

---

## Trade-offs

Due to limited development time:

- Historical stock trend visualization was not included.
- Analyst ratings were not integrated.
- Multi-agent reasoning was simplified.
- Real-time streaming responses were not implemented.

---

## Example Runs

### Apple

Recommendation: INVEST

Confidence: 88%

Reasons:
- Strong financial performance
- Consistent revenue growth
- Positive market sentiment

---

### Tesla

Recommendation: PASS

Confidence: 71%

Reasons:
- High valuation
- Increased competition
- Market volatility

---

### Microsoft

Recommendation: INVEST

Confidence: 91%

Reasons:
- Strong cloud business
- Healthy cash flow
- Stable long-term growth

---

## Future Improvements

- LangGraph multi-agent workflow
- Company comparison feature
- Interactive stock charts
- Portfolio analysis
- PDF report generation
- Sentiment analysis dashboard
- RAG using SEC filings
- Vector database integration
- Authentication
- Investment history

---

## AI Usage

AI was used throughout the development process to:

- Generate boilerplate code
- Design backend architecture
- Build API integrations
- Create prompt engineering logic
- Improve code quality
- Generate documentation

The final implementation was reviewed, modified, and tested before submission.

---

## Author
sakshi kumari
Sakshi Kumari

AI Product Development Engineer Internship Assignment
