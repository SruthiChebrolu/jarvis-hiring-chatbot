# Jarvis: AI Hiring and Career Chatbot

![Python](https://img.shields.io/badge/Python-3-blue)
![Keras](https://img.shields.io/badge/Keras-neural%20network-D00000)
![MySQL](https://img.shields.io/badge/MySQL-database-4479A1)

Jarvis is a web-based AI chatbot for hiring and recruitment. It helps job seekers find suitable roles, see which skills to learn next, and apply for jobs, and helps companies find candidates whose skills match their openings.

I built it during my internship at **TechEra, Hyderabad** (June to August 2020) as the **system architect** on a five-person team (project lead, UI lead, database admin, system architect and project guide).

> This repository documents the design. The original source code belongs to TechEra and is not published here.

## What it does

**For job seekers**
- Suggests suitable job roles from the candidate's resume
- Recommends technical and soft skills to learn to become market-ready
- Lists trending technologies and the roles that use them (career path page)
- Links to training courses from TechEra and other sites
- Searches and applies for job posts through the chat

**For companies**
- Filters candidates by the skills that matter for a role

## How it works

```
 User ──▶ Web chat UI ──▶ Login / sign-up (MySQL)
                              │
                              ▼
                    Intent classifier (Keras neural net)
                              │  matches the question to an intent tag
                              ▼
          ┌──────────────┬──────────────┬──────────────┐
          ▼              ▼              ▼              ▼
     Job search     Career path     Training     Fallback: "Sorry, we
     and apply      suggestions      courses      can't help you with that"
          │
          ▼
     MySQL: job seekers, companies, job posts, applications
```

- **Question answering:** intent-based. A neural network trained on example questions maps each message to a predefined tag, and the bot replies or redirects to the right page.
- **Neural network:** built with Keras, so the bot can handle questions worded in new ways instead of relying on hand-written rules.
- **Text extraction:** BeautifulSoup pulls text from web pages.
- **Data:** MySQL tables for job seekers, companies and job posts, seeded from TechEra's existing database and filled as users sign up.
- **Modular design:** each subsystem can be swapped out if an algorithm performs poorly, without breaking the rest.

## Requirements (from the BRD)

| ID | Requirement |
|---|---|
| FR-G-001 | The bot starts the conversation |
| FR-G-002 | The bot asks follow-up questions when it needs more information |
| FR-G-003 | The bot replies with text or redirects to the right page |
| FR-G-005 | New users can register, and their details are saved to the database |
| FR-G-010 | Errors return a list of what went wrong with the request |
| NFR-001 | Replies in under 15 seconds |
| NFR-002 | A 1 to 2 second delay between replies, so it feels like talking to a person |
| NFR-003 | Users sign in before querying the bot |
| NFR-008 | Unexpected input is handled, and the user is told when the bot cannot help |

## Testing

| Test | Expected | Result |
|---|---|---|
| Correct email and password | Login succeeds | Pass |
| Wrong email or password | Login fails with an error | Pass |
| Chat before signing in | Asks the user to log in | Pass |
| Irrelevant question | Asks the user to rephrase | Pass |
| Opening the chat | "Hello, This is Jarvis" | Pass |

## Scope limits

- English text only, no voice input
- Answers questions within its trained intents

## Tech stack

Python, Keras, BeautifulSoup, MySQL, web chat UI

## Author

Venkata Sai Sruthi Chebrolu · [Portfolio](https://sruthichebrolu.github.io) · [LinkedIn](https://www.linkedin.com/in/venkata10)
