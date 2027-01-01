# MarketingAgent: Nivrelo Client Hunter

An autonomous marketing agent that finds clients for **Nivrelo**, an AI-assisted quality engineering
and test automation consultancy (https://nivrelostudio.com/).

The agent runs on Claude. It looks for companies with a real, visible test automation problem,
qualifies them, writes a short personalised first message for each one, and adds them to the
Nivrelo sales pipeline sheet. Clean, approved first emails and follow-ups go out automatically; anything doubtful waits for Nandha.

## What's in this repo

| File | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The agent's standing orders. Every run reads this first: mission, hard rules, target segments, scoring, campaigns, where to look, and the report format. Edit it to change what the agent hunts for. |
| [APOLLO_SEQUENCES.md](APOLLO_SEQUENCES.md) | Draft email sequences A, B and C for Apollo. **Not live.** |

## What the agent does

1. **Finds leads** in the target segments: startups hiring QA, fintech and banking tech, mid-size tech
   with Selenium suites, software agencies without QA automation, Chennai SaaS, newly funded companies,
   and marketplace posts (Upwork, Fiverr, Contra). Markets: India, US, UK.
2. **Qualifies** each lead with a 1–5 fit score (visible automation problem, stack, fintech match,
   reachable decision-maker, contract-friendly). Only leads scoring 3 or more are kept.
3. **Drafts** a personalised first message (under 90 words) from one of three campaigns:
   - **A. Selenium to Playwright**: migration for teams with slow or flaky suites.
   - **B. Your QA gap**: new automation for startups and newly funded teams.
   - **C. White-label QA**: behind-the-scenes test automation for agencies.
   Messages are written in Nandha's own first-person voice, plain and short, with no AI-sounding phrases.
4. **Logs** each lead as a new row in the pipeline sheet (never overwrites or deletes rows, never
   adds a company twice).
5. **Reports** a short summary: new leads, top 3, and follow-ups that are due. On Fridays it adds a
   weekly tracking line.

## How it runs

- **Schedule:** 2 runs a day, every day (8:42 AM and 4:42 PM IST), as a scheduled Claude task.
- **Target:** keeps about 3 working days of ready, named leads at the current daily cap, and never pads with weak leads.
- **Free sources only:** public web pages, free job boards, free funding news and public marketplace
  posts. No paid credits (no Apollo enrichment or email reveals, no Upwork Connects) until Nandha
  lifts that rule.
- **Public information only:** no scraping behind logins and no guessing personal emails.
- **What sends on its own:** first emails and cadence follow-ups, only to a named person with a verified
  work email, using the exact approved message, within the daily cap, with no doubt flagged. Anything
  doubtful becomes a Gmail draft for Nandha. Replies to prospects, DMs, marketplace proposals and forms
  are always drafted for Nandha to send. The Apollo sequences stay off until Nandha approves each by name.
- **Follow-ups:** at most 5 emails per address, with growing gaps (0, +10, +50, +100, +200 working
  days). Any reply, bounce or "no" stops them.
- **Daily cap:** at most 5 emails a day in total (first emails and follow-ups together), spread out,
  with no ramp until Nandha says otherwise. Sending is paused until 4 January 2027. From 13 January, new first emails are sent by the company team,
  and this agent keeps finding leads, drafting and running the pipeline.
- **Task board:** each run also picks up open marketing tasks from Nivrelo's internal company board.

## How to command it

Tell Claude in the project thread, in any wording:

| Say | What happens |
|---|---|
| "Run now" | Runs immediately. |
| "Find 20 agencies in Bangalore" | One-off run with that focus. |
| "Focus on Upwork this week" / "only India" / "skip agencies" | Updates the priorities in AGENT.md. |
| "Research &lt;company&gt;" | Deep dive on one prospect plus a tailored message. |
| "Pause" / "resume" / "run at 7 AM" / "run Mon, Wed, Fri" | Changes the schedule. |
| "Stop" | Turns the schedule off. |

You can also edit AGENT.md directly; the next run picks up the change.

## What's deliberately not in this repo

No API keys or credentials, no contact lists or personal emails, and no pipeline data. Leads live in
the private pipeline sheet, not here.
