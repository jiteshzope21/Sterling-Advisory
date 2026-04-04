# Sterling Advisory

## AI-Powered Financial Decision Engine for India  
Not just a calculator. A Financial Guardrail.

---

## Problem

In India, millions of individuals take loans without fully understanding their financial capacity, risk exposure, or long-term consequences.  

This often results in:
- Debt traps  
- Financial instability  
- Poor financial planning  

---

## Insight

Traditional tools like EMI calculators provide isolated outputs but fail to answer a critical question:

"Is this financial decision actually safe?"

Users need a system that evaluates decisions, not just calculates numbers.

---

## Solution

Sterling Advisory is a financial decision intelligence system that helps users:

- Evaluate loan affordability using financial health metrics  
- Simulate risk under uncertain conditions  
- Understand long-term impact before committing  

It acts as a financial guardrail, preventing unsafe borrowing decisions.

---

## Key Differentiators

- Decision-focused system instead of a basic calculator  
- Integrated financial risk analysis  
- Loan vs investment opportunity cost evaluation  
- Stress testing under real-world scenarios  
- India-specific financial modeling  
- Fully functional without backend (demo mode)

---

## How It Works

1. User inputs income and expenses  
2. System computes financial health indicators (FOIR)  
3. Loan eligibility is calculated  
4. Stress scenarios simulate risk conditions  
5. Investment comparison highlights opportunity cost  

Outcome: Safer and more informed financial decisions

---

## Architecture

Frontend:
- HTML5
- CSS3
- JavaScript
- Chart.js

Backend:
- Node.js
- Express.js

Database:
- MongoDB

Authentication:
- JWT-based authentication
- Bcrypt password hashing

System Design:
- REST API architecture
- Modular financial computation logic
- Demo fallback mode for offline execution

---

## Features

- Financial dashboard with FOIR and budgeting insights  
- Advanced EMI calculator with amortization  
- Loan vs SIP comparison  
- Stress testing engine  
- Goal planning with inflation adjustment  
- CIBIL score simulation  
- Insight-based explanations  

---

## Financial Models

| Model        | Purpose                    |
|-------------|---------------------------|
| EMI         | Monthly payment calculation |
| FOIR        | Financial obligation ratio |
| SIP FV      | Future value of investment |
| Inflation   | Future cost projection     |
| Eligibility | Safe borrowing limit       |

---

## India-Specific Logic

- Currency formatting: INR (en-IN)  
- FOIR threshold: 50 percent  
- Inflation assumption: 6 percent  
- Processing fee: 2 percent plus GST  
- Tax alignment: FY 2026–27  

---

## API Endpoints

POST /api/auth/register  
POST /api/auth/login  
GET /api/auth/me  
PUT /api/auth/profile  

POST /api/advisor/emi  
POST /api/advisor/eligibility  
POST /api/advisor/stress  
POST /api/advisor/goal  

GET /api/health  

---

## Project Structure

sterling-advisory/

backend/  
├── models/  
├── routes/  
└── server.js  

frontend/  
├── index.html  
├── style.css  
└── js/  

.env.example  
package.json  
README.md  

---

## Quick Start

Frontend only:

npx serve frontend/

---

Full stack setup:

npm install  
cp .env.example .env  

Add environment variables:

MONGO_URI=your_mongodb_connection  
JWT_SECRET=your_secret  

Run:

npm start  

---

## Target Users

- First-time loan takers  
- Young professionals  
- Middle-class households  
- Financially unaware users  

---

## Why This Stands Out

- Focus on decision safety, not just calculation  
- Combines finance, risk, and behavioral insight  
- Built specifically for Indian users  
- Works independently of backend  
- Clean and structured implementation  

---

## Future Scope

- AI-driven financial advisor  
- Bank API integrations  
- Credit bureau integration  
- Mobile application  
- Predictive financial alerts  

---

## License

MIT License © 2026 Sterling Advisory

---

## Acknowledgment

Built for ITSAHACK2.0  
Team Control Alt Defeat  

---

## Final Statement

Sterling Advisory is designed as a financial safety system that enables users to make responsible and well-informed borrowing decisions.
