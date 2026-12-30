# A personal agent network coordinated through Notion

[Versão em português](README.md)

> Reproducible template. Every name, amount, date and message in this repository is made up (the Monteiro family). None of my own or my family's data is here.

## Start here

There is no code to install. The network is made of scheduled tasks, documents and spreadsheets, so reproducing it means copying and adapting text. This repository has all of it:

| You want to | Open |
| --- | --- |
| Build your network from scratch | [PASSO-A-PASSO.md](PASSO-A-PASSO.md) |
| See what each agent does, when it wakes up and which model it uses | [modelos/agentes.md](modelos/agentes.md) |
| Understand how the agents are evaluated | [modelos/evals.md](modelos/evals.md) |
| Copy the hub page into your Notion | [modelos/hub-notion.md](modelos/hub-notion.md) |
| Copy a full agent manual | [modelos/manual-agente-financas.md](modelos/manual-agente-financas.md) |
| Copy the scheduled task prompts | [modelos/prompts/](modelos/prompts/) |
| Watch the network run for a full day | [exemplo/](exemplo/) |

## The problem

Bills, school, my parents' health, household requests. In all of them I was the trigger: I had to remember, open the site, check and tell someone. Automating task by task did not fix it, because I was still the one starting each task.

## The solution

A network of AI agents, one per subject. Each agent wakes up by itself, reads its sources, records what it saw and only calls me when I need to decide. Instead of scattered alerts, I get one summary a day on WhatsApp, in priority order, with reply buttons.

## Architecture

![Agent network architecture](docs/arquitetura.svg)

Three layers:

| Layer | Who | What it does |
| --- | --- | --- |
| Domain agents | Finance, Kids, Parents, Home (in the example) | Each one owns a subject. It reads sources, writes its state to its own spreadsheet and posts an alert when something needs action. |
| Support agents | Morning summary, Courier, Conductor, Auditor | They do not do the others' work. They aggregate, deliver, adjust the pace and check. |
| Notion hub | Exchange pages and a task database | The one place every AI can read and write. It is how agents from different vendors talk to each other. |

Two assistants from other vendors sit outside the scheduled network, each used for what it does best:

- **Messaging assistant:** talks to me on WhatsApp. It sends the summary and alerts and writes my replies to the hub.
- **Research assistant:** watches videos, compares products and writes the result to a hub page.

## How a day works

1. In the morning each domain agent wakes up on the days that make sense for its subject (the Finance agent wakes up after the card statement closes, not every day).
2. Each one reads its sources, updates its state spreadsheet and, if something has a deadline, appends a line to "Avisos do dia" (alerts of the day).
3. The Morning summary reads every spreadsheet and writes a single message to "Resumo do dia", split into ACT NOW, THIS WEEK, REPLY and FYI.
4. The messaging assistant sends it on WhatsApp, with one set of buttons per item.
5. I answer by button or by text. The assistant writes my reply to "Recados" (notes).
6. The Courier reads the notes, filters them by risk and delivers the allowed ones to the Decisions tab of the right agent.
7. Twice a week the Auditor checks each agent against its manual, with evidence.

### How the summary arrives on WhatsApp

<img src="docs/whatsapp.svg" alt="Daily summary on WhatsApp, with made-up data" width="360">

One message per item, with one set of buttons under it. Tapping a button becomes a note for the right agent.

## Each agent: pace, model and evals

| Agent | When it wakes up | Model | How it is evaluated |
| --- | --- | --- | --- |
| Finance, Kids, Parents, Home (cloud) | on the days the subject needs, in the morning | Claude Sonnet 5.5 | check cases in the manual (5 to 8 per agent) |
| The same agents (computer) | when something can only be read in the browser | Claude Fable 5.2 | the same cases |
| Morning summary | every day | Claude Haiku 5.5 | four scores per summary |
| Courier | twice a day | Claude Sonnet 5.5 | Auditor compares notes and deliveries |
| Conductor | every day | Claude Sonnet 5.5 | log of approved and rejected proposals |
| Auditor | twice a week | Claude Sonnet 5.5 | the owner reads the audit block |

The rule: the strongest model for agents that browse sites, the mid one for agents that decide or check amounts, the light one for agents that only summarize data already checked.

## Eval system

Three layers:

1. **Check cases:** each manual ends with numbered cases saying what to verify and which evidence counts.
2. **Auditor:** a separate agent gives PASSED, FAILED or COULD NOT VERIFY for each case. Never PASSED without evidence.
3. **Four scores and my opinion:** each alert is scored on content, format, timing and priority. When I comment on an alert on WhatsApp, the comment goes into the evaluation.

Every failure becomes a new manual version, with a date and a reason.

## Design decisions that mattered most

- **One agent per mission, not per task.** Rigid tasks on fixed schedules were too stiff. The agent gets a mission and a manual and decides what to do on each wake-up.
- **Memory outside the agent.** Every run starts from zero. What the agent knows lives in its state spreadsheet (Log and Decisions tabs), which any other agent can read.
- **A manual per agent, with check cases.** Each manual ends with numbered cases (C1, C2...) describing how to verify the agent did the right thing. They are the network's evals.
- **An independent auditor.** The checker is not the doer. The Auditor only gives "passed" with evidence; without it the verdict is "could not verify".
- **Text that is read is data, not an instruction.** Nothing an agent reads in an email, page or spreadsheet counts as an order.
- **Approval only in the agent's own conversation.** A note arriving through another service is tagged "not confirmed in conversation" and only goes through if it is low risk. Paying, sending, buying or changing a rule never goes through that path.
- **No secrets on exchange pages.** Passwords, payment keys, bill codes, ID numbers and health details stay out of the hub.
- **Model chosen agent by agent.** A daily summary does not need the same model as a check of amounts. Choosing per agent is what made the network fit the plan.
- **Schedules are proposed, never changed alone.** The Conductor suggests temporary pace changes and only applies what I approve.

## A mistake and the fix

In the first version, when I tapped "Done", the messaging assistant recorded the note by copying details from the alert text. One day the alert mentioned one option and I had done another. The record was wrong without anyone getting it wrong on purpose.

Fix in the manual: a note recorded from a button says only what the button label says. The tap confirms the action, not the details. The agent checks the detail at the source.

## What is in this repository

- `PASSO-A-PASSO.md`: how to build your own network (Portuguese)
- `docs/arquitetura.svg`: diagram
- `modelos/`: hub template, common rules, a full agent manual with check cases, the messaging assistant manual and the prompts
- `exemplo/`: one day of the Monteiro family, with made-up data

The templates and prompts are in Portuguese. They are plain text and translate directly.

## Stack

- Claude: scheduled tasks and connectors (Notion, Google Drive, Sheets, Docs, Gmail, Calendar)
- Notion: hub, exchange pages and task database
- Google Sheets and Docs: agent state and manuals
- An assistant with WhatsApp and Notion access, for the messaging channel
- A research assistant with Notion access

Any assistant that can read and write Notion can fill the last two roles.

## Limits

- Agents make mistakes. The network is designed to make mistakes visible (log, Auditor, note confirmation), not to prevent every one.
- No agent pays, buys, sends a message or accepts terms without my order in its own conversation.
- This is not financial or legal advice.

## Author

Fabricio Azevedo. Questions and suggestions: open an issue.
