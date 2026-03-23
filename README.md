# Neuron Project Documentation

This repository is a public documentation and architecture repository for **Neuron**, an independent project I worked on during 2018-2019.

Neuron was designed as an email-driven sales intelligence platform focused on **customer relationship health**. The system ingested email activity from Gmail and Outlook, parsed MIME email content, stored indexed communication data in AWS search infrastructure, and exposed the resulting insights through APIs and mailbox integrations.

## Architecture Diagram

![Neuron architecture animation](./assets/architecture/neuron-architecture.gif)

## What this repository includes

- high-level product overview
- architecture documentation
- tech stack summary
- repo/module breakdown
- setup and run notes from the original project
- product screenshots
- an animated AWS architecture GIF for the audit-mailbox processing flow

## Screenshots

![Main screen](./assets/screenshots/MainScreen.png)
![Insights](./assets/screenshots/Insights.png)
![Search user](./assets/screenshots/SearchUser.png)

Additional screenshots:

- [Team view](./assets/screenshots/TeamView.png)
- [Client view](./assets/screenshots/ClientView.png)
- [Child view](./assets/screenshots/ChildView.png)

## Documents

- [Overview](./docs/01-overview.md)
- [Architecture](./docs/02-architecture.md)
- [Tech stack](./docs/03-tech-stack.md)
- [Repo structure](./docs/04-repo-structure.md)
- [Setup and run](./docs/05-setup-and-run.md)
- [Risks and next steps](./docs/06-risks-and-next-steps.md)

## Project summary

During a career break, I independently worked on Neuron, an email-driven sales intelligence platform that integrated Gmail and Outlook, parsed communication data in MIME format, processed and indexed the results in AWS, and surfaced customer relationship insights through APIs and mailbox add-ins.

## Notes

- This repository is intended as a **project documentation repo**, not a production-ready deployment.
- Sensitive credentials and internal code from the original project are intentionally not included here.
- The documentation is based on the original codebase and the architecture work extracted from it.
