![Applicant Tracking: A job's candidates by stage. Each card shows the candidate's name, the days since applying, the average score and the interviewers.](.github/applicant-tracking.png)

# Applicant Tracking

An open source applicant tracking system for a hiring team, with a public careers page, a pipeline board, interviewer scorecards and resume uploads. Use the applicant tracking system as it is, or ask an AI agent such as Claude Code for each change your hiring team needs.

**[Run the applicant tracking system on your machine](https://elements.dev/apps/applicant-tracking)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Careers page.** Visitors see the open roles, read a job posting and apply with their contact details, an answer to the job's question and a PDF resume.
- **Pipeline board.** Each job has a board with the stages Applied, Screen, Interview, Offer, Hired and Rejected. An admin drags a candidate card to the next stage and every open board shows the move.
- **Candidate page.** One page holds the application, the resume preview, the notes and the stage. An admin changes the stage from a menu.
- **Interviewer scorecards.** An interviewer rates skills, communication and ownership, gives a recommendation and writes comments. The card on the board shows the average score.
- **Assigned interviewers.** An admin assigns interviewers to a candidate. An interviewer sees only the candidates assigned to that interviewer.
- **Applicant emails.** A candidate gets a confirmation email after applying. An admin can send a rejection email when a candidate moves to Rejected.

## Elements

You continue building the applicant tracking system with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This applicant tracking system is built with these parts of Elements:

- **Live tables.** The candidates on a pipeline board update on every open board when an admin moves a card or a new application arrives.
- **Sign-in and sessions.** Admin and interviewer accounts, with checks that limit an interviewer to the assigned candidates.
- **File uploads.** The application form sends the PDF resume, and the candidate page previews it.
- **Email.** The application confirmation and the rejection note are email templates.
- **RPC functions.** The browser calls server functions directly to add notes, save scorecards and assign interviewers.
- **Migrations.** SQL files define the tables and the sample jobs and candidates, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
