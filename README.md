<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="HEXZ. One custom Django system instead of five paid tools: about $1,400 a month became about $90.">
</picture>

# Huzaifa Sabah Uddin

Python and Django backend developer in Karachi, working with teams worldwide. Also known as Hexz.

**[Website](https://hexz.up.railway.app/)** · **[Quillnest](https://usequillnest.com/)** · **[LinkedIn](https://www.linkedin.com/in/huzaifa-sabah-uddin)** · **[Email](mailto:huzaifasabah@gmail.com)**

I joined a company where everyone's work was in Slack, Asana or Basecamp, and nobody could pinpoint where a job was stuck. Fixing it was outside my job description. I built it anyway, and it saves that agency $15,600 a year. Then I built the client's side of the same problem as my own product.

## Quillnest Projects

**One real-time system that took over from Basecamp, Asana, Trello, Slack bots and spreadsheets.** A digital agency runs its clients, teams and tasks on it, and no task counts as done until someone approves it.

<a href="https://hexz.up.railway.app/projects/quillnest-projects/"><img src="assets/quillnest-projects.png" width="100%" alt="Quillnest Projects dashboard with two completion requests to review, open deliverables and workspaces. The names are samples."></a>

- **Live updates:** WebSocket notifications through Django Channels and Redis, plus Slack DMs, web push and email from Celery workers.
- **Fast all day:** Redis fragment caching under versioned keys, so a change shows at once. List views are audited for N+1 queries, and Locust and k6 cover load testing.
- **Safe under two clicks at once:** deleting and archiving run in transactions with row locks.
- **Permissions and proof:** role-based access, an approval history on each task, and more than 1,000 automated tests.

[Read the case study](https://hexz.up.railway.app/projects/quillnest-projects/) · [See it live](https://blink.usequillnest.com/) · Built in-house for one agency, first shipped as TopsoftDigitals Connect

## Quillnest

**My own SaaS: a client portal for studios and agencies that keeps every "yes" on record.** Each project has one page for its chat, files, proposals, signed terms, approvals and invoices. It is live from $23.99 a month, and clients join free.

<a href="https://hexz.up.railway.app/projects/quillnest/"><img src="assets/quillnest.png" width="100%" alt="A Quillnest project page with the client conversation, an approval request and deliverables, one of three approved. The project is a sample."></a>

- **Multi-tenant:** each company gets its own organization and each brand its own workspace. Clients see only the projects they were given.
- **Approvals that hold up:** the files a client approved are stored as copies, so a later edit can't change what they agreed to. Signatures record the name, time, IP address and a hash of the content.
- **Replies by email:** a client's answer joins the chat only if it comes from their own address and passes the mail server's sender checks.
- **Invoice numbers without gaps:** issuing locks one row and takes the next number in the same transaction. Corrections are credit notes.
- **Built to keep working:** chat falls back to HTTP when a network blocks WebSockets, billing webhooks are signed and safe to repeat, and there are more than 1,800 automated tests.

[Read the case study](https://hexz.up.railway.app/projects/quillnest/) · [usequillnest.com](https://usequillnest.com/)

## Smaller builds

- **[Publishing dashboard](https://github.com/Iamhuzaifasabahuddin/BlinkDigitally):** about 6,000 lines of Python that removed 12+ hours of manual reporting a week. It reads the team's Google Sheets, draws the charts, exports Excel and PDF reports, and sends review reminders to Slack. Streamlit, Pandas, Plotly. [Case study](https://hexz.up.railway.app/projects/publishing-dashboard/)
- **[Cafe 1947](https://www.cafe-1947.com/):** a restaurant website with online booking that replaced phone and paper. Every confirmed table lands in a Notion ledger. Streamlit, Notion API. [Case study](https://hexz.up.railway.app/projects/cafe-1947/)

## What I work with

| Area | Tools |
|---|---|
| **Languages** | Python, Java, JavaScript |
| **Frameworks** | Django, Django Channels, FastAPI, Flask, Spring Boot, Streamlit, htmx |
| **Data** | PostgreSQL, PgBouncer, Redis, MySQL |
| **Async and messaging** | Celery, WebSockets, Slack API, web push |
| **Delivery** | Docker, GitHub Actions, Railway, AWS S3 |

I studied software engineering at the University of Leicester, where my team came second in IBM SkillsBuild 2023 among more than 30 groups. I led it as scrum master and ran the backend.

## Work with me

I build custom internal tools, Django and REST API backends, and automations, and I fix slow Django apps. Projects start from $500, and I reply within 24 hours.

**[Tell me what to replace](https://hexz.up.railway.app/contact/)** · [Services and prices](https://hexz.up.railway.app/services/)
