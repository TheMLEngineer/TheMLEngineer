# Karthikeyan Muthu

**Senior Software Engineer · Server validation and Python test automation · HCLTech, Chennai**

I write the Python automation that validates bare-metal data-centre servers: the tests, the failure triage, and results a hardware team can act on.

**Looking for:** senior hardware validation, system validation or test automation roles.
Chennai, open to Bengaluru and Hyderabad. Notice period 90 days.

[Website](https://karoptimus.com/) · [Résumé (PDF)](https://karoptimus.com/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/themlengineer/)

## What I do at work

- Design, build and maintain Python test automation that validates bare-metal data-centre servers
- Write platform-level changes so the tests support different server configurations
- Run manual and automated tests end to end: scheduling, failure triage, results and dashboards
- Turn requirements into test changes with hardware, software and QA teams
- Document tests, defects and procedures for handover

## Projects

**[KarOptimus](https://github.com/TheMLEngineer/karoptimus)** checks a Linux machine for silent hardware faults before you run AI on it: processor, memory, graphics card, drive, cooling and network.
Each of its 71 tests must first catch a fault planted on purpose, or it gives no verdict. Every run can be replayed to the same verdict, byte by byte.
I designed it. The code was written by Claude, an AI.

**[GPU PCIe link check](https://karoptimus.com/)** loads a GPU and reads its PCIe link speed and width under load, so a link that quietly dropped to fewer lanes is caught.
On my laptop it held Gen4 x8 in all 36 readings. In simulation it caught all 10 planted link faults. Code by Claude, an AI, run and checked by me.

## Skills

Python · pytest · Linux · Git · CI/CD (GitHub Actions) · PostgreSQL · server hardware (blade and rack) · PCIe · test triage and root-causing

## Before HCLTech

**Project Engineer, Wipro** (2018–2022): Python automation for data collection and monitoring; a Python script to migrate Mule ESB 3.8.4 to 3.9.4 on RHEL.
B.E. Computer Science and Engineering, 2018.

<sub>Views and projects here are my own, not my employer's.</sub>
