# Executive Job Search and Shortlist System

> Finds, scores and shortlists senior roles for executive career clients, with team review before anything reaches the client.

**Industry:** Executive Career Coaching and Recruitment

**Built for:** An executive career strategy consultancy (name withheld for confidentiality)

## Demo

[Demo video coming soon]

---

## The Problem

Finding suitable roles for senior professionals meant searching job sites for each client, checking every posting against their target title, industry, location and seniority, and remembering what had already been seen. The work grew with every new client, and good roles were easy to miss.

---

## The Solution

A scheduled system that searches for new roles for each active client, filters out repeats, scores what is left and saves the strongest matches for the team to review. Approved roles are sent to the client, client feedback comes back to the team, and failures are logged and reported.

---

## How It Works

**1. The team adds a client and reviews a ready shortlist.** Each client is one row in a Google Sheet with their target roles, sectors, location, specialisms, work preference and CV link. Nobody on the team needs to open n8n.

![Clients tab](images/06-clients-tab.png)

**2. The system searches for jobs every day.** For each active client it prepares search filters, matches their sectors to industry categories and searches TheirStack for recent postings. A CV summary is prepared once and saved for reuse.

![Daily job search workflow](images/01-daily-job-search.png)

**3. Repeats and poor matches are removed.** Jobs already seen are dropped, and location and job requirements are checked before scoring.

**4. Each remaining job is scored.** Role, industry and location must each score at least 65, and seniority at least 80. Up to five of the best matches per client are saved with a short reason for the match.

![Jobs Seen tab](images/07-jobs-seen-tab.png)

**5. Every run is recorded.** The log shows how many jobs were found, how many were new and why nothing was saved, when that happens.

![Run log](images/08-run-log-tab.png)

**6. The team receives the new matches by email.** Rows are then marked so the same job is not sent to the team twice.

![Team shortlist workflow](images/02-team-shortlist.png)

**7. Only approved jobs go to the client.** A reviewer marks each job as approved or rejected. The delivery workflow emails approved roles and marks them as sent.

![Approved job delivery workflow](images/03-approved-job-delivery.png)

**8. Clients give feedback.** A form records how well a job matched and what was wrong. The team is emailed as soon as a response arrives.

![Feedback alert workflow](images/04-feedback-alert.png)

![Feedback tab](images/10-feedback-tab.png)

**9. Failures do not go unnoticed.** Any workflow error sends an email alert and is written to an errors tab with the failed step.

![Error alert workflow](images/05-error-alert.png)

![Errors tab](images/09-errors-tab.png)

---

## Tech Stack

| Tool | Role |
|---|---|
| **n8n** | Runs the five workflows |
| **TheirStack** | Source of job postings |
| **OpenAI GPT-4o-mini** | Summarises CVs, matches industries and scores jobs |
| **JavaScript** | Filtering, validation and email formatting |
| **Google Sheets** | Client list, job history, logs, errors and feedback |
| **Google Docs** | Source of client CVs |
| **Google Forms** | Collects client feedback |
| **Gmail** | Team shortlists, client emails and alerts |

---

## Results

- Job searching, duplicate checks and first-pass screening now run on a daily schedule.
- The team reviews a scored shortlist instead of searching for each client by hand.
- Nothing is sent to a client without approval.
- Every run and failure leaves a record the team can check.

*Screenshots have been cropped and client details hidden.*

---

## About

Built by **Charles Emmanuel**, AI & Automation Systems Engineer.
Lagos, Nigeria | [LinkedIn](https://linkedin.com/in/charles-emmanuel-automation) | charlestaylurr@gmail.com

I build systems that remove repetitive manual work so teams can focus on what actually matters. If your business is losing time or money to broken processes, reach out.
