# TeamBuilder AI™ – Smart Hiring Copilot (MVP – Single-File SaaS™)

**TeamBuilder AI™** is a Smart Hiring Copilot that helps small and mid-size businesses hire with more clarity and less guesswork.  
It doesn’t replace humans or auto-reject candidates — it gives structured, AI-powered **advice** so hiring decisions are sharper, faster, and more consistent.

> **Tagline:** *Write the job. Read the resumes. Advise the decision.*

---

## 🎯 What This MVP Does

This MVP is a **front-end only** prototype, built as a Single-File SaaS™ (`index.html`).  
It demonstrates the full flow of the TeamBuilder AI™ experience:

1. **Role Profile Builder (Source of Truth)**  
   Define the role clearly:
   - Title & seniority  
   - Work type (remote / hybrid / on-site) and location/time zone  
   - Role mission (why this role exists)  
   - Top responsibilities  
   - Must-have and nice-to-have skills  
   - Company snapshot and culture  

   This becomes the **single source of truth** for every other module.

2. **JobMagnet Lite™ – Multi-Channel Job Ad Generator**  
   From the Role Profile, the app generates:

   - **LinkedIn-style job ad** – long form, keyword-rich  
   - **Generic job board ad** – structured for sites like Indeed/ZipRecruiter  
   - **Social & referral snippets** – short posts + referral DM text  

3. **Resume Fit Analyzer (Simulated)**  
   Paste resume text and TeamBuilder AI™ simulates:

   - A Fit Score (0–100) with labels like *Strong Hire / Consider / Longshot*  
   - A quick snapshot of the candidate in the context of the Role Profile  
   - Strengths and watch areas  
   - 3–5 suggested interview questions  

4. **Interview Notes → Advisory Recommendation (Simulated)**  
   Paste your interview notes and TeamBuilder AI™ returns:

   - A concise summary based on your notes  
   - Alignment comments with the Role Profile  
   - An **advisory** recommendation: *Hire / Maybe / No* with reasoning  
   - Follow-up questions you can use in a second round  

> ⚠️ All recommendations are **advisory only**.  
> TeamBuilder AI™ is designed as decision support — not an automated hiring engine.

---

## 🧱 Tech Stack

- **HTML5** – Single-page structure  
- **CSS** – Custom layout, colorful gradient background, responsive design  
- **Vanilla JavaScript** – Simple stubs simulating AI behavior

No frameworks, build tools, or backend in this MVP.  
External dependencies:

- Google Fonts (Inter)  
- A sample hero image from Pexels (you can replace it with your own)

---

## 📁 Project Structure

Single-File SaaS™ = everything in one HTML file:

```text
.
├── index.html   # UI, styling, and JS stubs for TeamBuilder AI™ MVP
└── README.md    # This file
