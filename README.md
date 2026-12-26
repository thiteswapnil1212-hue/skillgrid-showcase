# SkillGrid - Placement Preparation Project

**Live demo:** https://skill-grid-weld.vercel.app/

SkillGrid is a placement-preparation project I built as a student. It helps students practise DSA and aptitude questions, take company-pattern mock tests, and prepare with AI mock interviews, daily plans and progress tracking in one place.

## Honest numbers

- 4,772 DSA questions
- 90 companies
- 1,152 aptitude questions
- 24 subtopics
- 13 company mock-test patterns

Questions are original pattern practice. They are not real past papers, and SkillGrid is not affiliated with any company.

## Live features

- DSA
- Company DSA
- Aptitude
- System Design
- Learn Path
- Build Projects
- Mock Tests
- Free Certificate (Silver 70-84%, Gold 85%+)
- AI Mock Interviews
- Daily Plan
- AI Study Plan
- Daily Question
- Tasks
- Habits
- Mistake Book
- Friends
- Duels
- Coding judge
  - Offline support
    - Android APK
- Leaderboard

## Screenshots

![Dashboard](screenshots/dashboard.png)

![DSA](screenshots/dsa.png)

![Mock Interview](screenshots/mock-interview.png)

![Mock Test](screenshots/mock-test.png)

## Architecture

```mermaid
flowchart LR
    A[Next.js app] --> B[Supabase]
    A --> C[Practice Banks]
    A --> D[AI Interview Engine]
    D --> E[Groq - primary]
    D --> F[Gemini - fallback]
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend and app | Next.js |
| Language | TypeScript |
| Database and auth | Supabase |
| AI interview engine | Groq (primary), Gemini (fallback) |
| Hosting | Vercel |

## Roadmap (planned, not live)

Planned features are not live yet. This section will be updated only when a feature is actually shipped.

- More company patterns and question sets
- More interview practice modes

## About this repo

This is a public showcase repo for the project. It does not contain the SkillGrid source code.

Built by Swapnil Thite, a 2nd-year AI & DS student at DY Patil Institute of Technology, Pune.
GitHub: https://github.com/thiteswapnil1212-hue
Open source: 1 pull request merged into AFFiNE, 16 more in review.
