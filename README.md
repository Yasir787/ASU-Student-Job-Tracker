# ASU Student Job Tracker

## 📌 Problem Statement
Finding on-campus jobs at Arizona State University can be time-consuming. Students often have to check multiple sources manually, risking missing out on opportunities due to deadlines or slow application responses.

## 🎯 Project Goal
Build a web application that **automatically tracks and displays ASU on-campus job listings** with filtering, search, and optional email notifications — saving students time and helping them apply before deadlines.

---

## 📋 Scope

### **Must-Have Features (MVP)**
1. **Job Scraper**
   - Extract job title, department, location, deadline, and job posting link from ASU's job portal.
2. **Database Storage**
   - Save job listings in a database.
   - Keep data fresh with daily updates.
3. **Backend API**
   - Provide endpoints for retrieving job data and filtering by department/location.
4. **Frontend Dashboard**
   - Search and filter jobs.
   - Display jobs in a clean, responsive UI.

### **Optional Features (Nice-to-Have)**
- Email alerts for new job postings.
- Highlight jobs that are closing soon.
- Mobile-optimized layout.

---

## 🛠 Tech Stack

| Layer        | Technology           | Reason |
|--------------|----------------------|--------|
| **Backend**  | FastAPI               | Modern, fast, and designed for APIs. |
| **Scraper**  | Requests + BeautifulSoup | Simple and effective for HTML parsing. |
| **Database** | SQLite (dev) → PostgreSQL (prod) | Easy to set up, scalable later. |
| **Frontend** | React.js + Tailwind CSS | Modern UI framework with responsive styling. |
| **Hosting**  | Render (backend) + Netlify (frontend) | Free tiers, quick deployments. |

---

## 📆 Development Plan
- **Week 1:** Planning & setup.
- **Week 2:** Backend scraper + database.
- **Week 3:** Frontend UI.
- **Week 4:** Extra features + polish.
- **Week 5:** Deployment.
- **Week 6:** Documentation + portfolio updates.

---

## 🚀 Expected Impact
This project will:
- Reduce the time needed to find relevant jobs.
- Prevent students from missing deadlines.
- Demonstrate full-stack development skills to potential employers.
