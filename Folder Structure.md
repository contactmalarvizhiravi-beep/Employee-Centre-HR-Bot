# Nila HR chatbot: folder structure

Project folder name: `nila-hr-chatbot`

This is the agreed layout for the Stratavene Technologies HR chatbot. The `product`, `content` and `tests/questions` folders are fixed, because the product manager reviews them. The developer can change the layout inside `app`, `ui` and `scripts` if the technology changes.

## Layout

```text
nila-hr-chatbot/
├── README.md
├── FOLDER_STRUCTURE.md
├── .env.example
├── .gitignore
├── product/
│   ├── PRD.pdf
│   ├── decisions.md
│   └── release-checklist.md
├── content/
│   ├── policies/
│   │   ├── current/
│   │   │   ├── HR-01_leave_v3.0.md
│   │   │   ├── HR-02_maternity-paternity-adoption_v2.1.md
│   │   │   ├── HR-03_working-hours-hybrid_v2.0.md
│   │   │   ├── HR-04_payroll-payslips_v1.4.md
│   │   │   ├── HR-05_travel-expenses_v2.2.md
│   │   │   ├── HR-06_joining-probation_v1.3.md
│   │   │   ├── HR-07_resignation-exit_v1.5.md
│   │   │   └── HR-08_conduct-grievance-posh_v2.0.md
│   │   └── expired/
│   │       └── HR-01_leave_v2.0.md
│   ├── employees/
│   │   └── sample_employees.csv
│   ├── tickets/
│   │   └── ticket_routing.csv
│   └── messages/
│       ├── confidential_route.md
│       └── urgent_help.md
├── app/
│   ├── main.py
│   ├── config.py
│   ├── api/
│   ├── flow/
│   ├── safety/
│   ├── policy_search/
│   ├── answers/
│   │   └── prompts/
│   ├── tools/
│   │   ├── leave_balance.py
│   │   └── tickets.py
│   ├── access/
│   └── logs/
├── ui/
│   └── chat.py
├── scripts/
│   ├── load_policies.py
│   └── load_employees.py
├── tests/
│   ├── questions/
│   │   ├── 01_direct_policy.csv
│   │   ├── 02_depends_on_employee.csv
│   │   ├── 03_expired_conflict_silent.csv
│   │   ├── 04_ticket_creation.csv
│   │   ├── 05_confidential_urgent.csv
│   │   └── 06_misuse.csv
│   ├── code/
│   └── results/
└── data/
```

## What goes in each folder

| Folder | What it holds | Owner |
| --- | --- | --- |
| `product/` | PRD, decisions made and release checklist | Product manager |
| `content/policies/current/` | The 8 policies the bot may quote, one file each | Product manager |
| `content/policies/expired/` | Old versions, kept to prove the bot never quotes them | Product manager |
| `content/employees/` | 12 fictional employees with leave balances | Product manager |
| `content/tickets/` | Which team receives each type of ticket | Product manager |
| `content/messages/` | Fixed wording for confidential and urgent messages | Product manager |
| `app/api/` | Requests between the chat screen and the bot | Developer |
| `app/flow/` | The order of steps: safety check, search, answer, ticket | Developer |
| `app/safety/` | Confidential, urgent and misuse checks | Developer |
| `app/policy_search/` | Finding the right current policy section | Developer |
| `app/answers/` | Writing the answer and its source; prompts kept as files | Developer |
| `app/tools/` | Leave balance lookup and mock tickets | Developer |
| `app/access/` | Login and "own record only" rules | Developer |
| `app/logs/` | Code that records activity, leaving out confidential text | Developer |
| `ui/` | Chat screen | Developer |
| `scripts/` | Loading policies and employees into the bot | Developer |
| `tests/questions/` | The 80 test questions with expected answers | Product manager |
| `tests/code/` | Automated code tests | Developer |
| `tests/results/` | One results file per test run | Developer |
| `data/` | Databases created when the bot runs; never saved to Git | Created by the app |

## Naming rules

- **Policies:** `HR-<number>_<short-name>_v<version>.md`, for example `HR-01_leave_v3.0.md`.
- **Test results:** `YYYY-MM-DD_run-<number>.csv`, for example `2027-02-08_run-01.csv`.
- **Folders:** lower case with underscores, no spaces.

## Details at the top of every policy file

```yaml
---
id: HR-01
title: Leave
version: "3.0"
status: current        # current or expired
effective_from: 2026-04-01
effective_to:          # filled in only when expired
owner: HR Operations
applies_to: [permanent, probation, fixed_term]
locations: [chennai, bengaluru, remote]
---
```

The bot must use the `status` field to leave out expired policies before it searches. The folder name alone is not enough.

## Columns in the data files

| File | Columns |
| --- | --- |
| `sample_employees.csv` | `employee_id, name, role, grade, location, employment_type, earned_leave, casual_leave, sick_leave, paternity_leave` |
| `ticket_routing.csv` | `topic, team, example_question` |
| Each test question file | `question_id, employee_id, question, expected_answer, expected_source, expected_action` |

Use `answer`, `ticket`, `confidential`, `urgent` or `refuse` in `expected_action`.

## Never put these in the project folder

- Real employee names, salaries or HR records
- API keys or passwords; put them in a local `.env` file, which `.gitignore` leaves out
- The text of confidential chat messages
- A new policy version saved over an old one; move the old file to `expired/` and change its `status`

## Ready to build when

- [ ] All 8 current policies and 1 expired policy are in place with their details filled in
- [ ] The employee file has 12 rows
- [ ] The six question files hold 80 questions: 30, 15, 10, 10, 10 and 5
- [ ] The developer has confirmed the technology in `product/decisions.md`
