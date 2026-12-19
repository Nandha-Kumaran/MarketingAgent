# Nivrelo Apollo sequences (drafts, not live)

Status: **waiting for Apollo to be connected and for the founder's go-ahead.** Nothing here sends until
the founder approves each sequence by name.

Sending mailbox: nivrelostudio@gmail.com (connected inside Apollo by the founder).
Daily cap: 15 new contacts a day across all three sequences (roadmap: 10–20 personalised emails a day).
Keep it low for the first 2 weeks so a new Gmail mailbox doesn't land in spam.
Schedule: weekdays, 9:30 AM–5:30 PM in the contact's time zone. Stop on reply, bounce or meeting booked.

Variables: `{{first_name}}`, `{{company}}`, and one custom field the agent fills per contact:
`{{nivrelo_hook}}`: one specific sentence about them (their job post, funding, stack or service gap).
Signature on every step: "Nandha" / "Nivrelo · nivrelo.pages.dev". These drafts must be rewritten in
Nandha's own first-person voice (see the Voice section of AGENT.md) before they go into Apollo.

---

## A. Selenium to Playwright (migration)
For: teams with Selenium / Cypress suites (mid-size tech, fintech, banking tech). Titles: QA Manager,
QA Director, Engineering Manager, VP Engineering.

**Step 1, day 0. Subject: {{company}}'s Selenium suite, faster and stable**
Hi {{first_name}}, {{nivrelo_hook}}
Nivrelo moves Selenium suites to Playwright + TypeScript in stages, with both running side by side, so
nothing is lost. Teams usually see shorter runs and far fewer flaky failures. Our Founding Client
Program is a paid pilot: 10–15 of your tests migrated, with a before-and-after report, from ₹25,000
($400–$700), plus 30 days of free fixes. Worth a 15-minute call?

**Step 2, day 3. Reply in the same thread**
Hi {{first_name}}, bumping this in case it got buried. Happy to share how we'd pick the first 10–15
tests to migrate for {{company}}.

**Step 3, day 7. Subject: before / after**
Hi {{first_name}}, one concrete idea: we take your slowest, flakiest Selenium tests, rewrite them in
Playwright, and show you the run time and pass rate side by side. If it doesn't help, you've spent a
fortnight, not a quarter. Open to it?

**Step 4, day 14. Reply in thread**
Last note from me. If migration isn't a priority right now, no problem. If that changes, we're a
message away.

---

## B. Your QA gap (new automation)
For: startups, SaaS and newly funded companies hiring QA or with no automation. Titles: CTO,
technical founder, VP Engineering, Engineering Manager.

**Step 1, day 0. Subject: {{company}}: automated tests on your key flows in 10 days**
Hi {{first_name}}, {{nivrelo_hook}}
Nivrelo sets up Playwright tests on your 10–15 most important flows, running in CI on every pull
request, with reports, docs and a demo for your team. For our first three clients it's a paid proof of
concept from ₹25,000 ($400–$700), with 30 days of free fixes. Open to a 15-minute call?

**Step 2, day 3. Reply in thread**
Hi {{first_name}}, bumping this. Happy to send a short video of what week one would look like for
{{company}}.

**Step 3, day 7. Subject: one live example**
Hi {{first_name}}, here's one: for EN Mathura Gold Jewellery we run Playwright tests on the live store,
so a broken checkout gets caught before customers see it. Same idea for {{company}}'s core flows.
Worth a quick chat?

**Step 4, day 14. Reply in thread**
Last note from me. If automated tests aren't a priority now, no problem at all. If that changes,
we're a message away.

---

## C. White-label QA (agencies)
For: software agencies under 100 staff with no QA automation service. Titles: founder, CEO, CTO, delivery head.

**Step 1, day 0. Subject: white-label test automation for {{company}} projects**
Hi {{first_name}}, {{nivrelo_hook}}
Nivrelo can be your behind-the-scenes test team: Playwright and Appium tests for your client
projects, wired into CI and maintained, invoiced to {{company}} at ₹1,000 ($25) an hour. You sell
tested releases without hiring. Could we try it on one current project?

**Step 2, day 4. Reply in thread**
Hi {{first_name}}, bumping this. Is there a client project going live soon where a test suite would
help?

**Step 3, day 10. Reply in thread**
Last note from me. If you ever need QA automation capacity for a client, we're a message away.

---

## What the agent does each run once this is live
1. Find leads (AGENT.md), then use Apollo to find the named decision-maker and a verified work email.
2. Skip anyone without a verified email, anyone already in Apollo or the Pipeline sheet, and
   anyone in a "do not contact" list.
3. Create the contact in Apollo with `nivrelo_hook` filled, add it to sequence A, B or C, and log the
   row in the Pipeline sheet with Status "Contacted" and Next date = step 2's date.
4. Report replies and booked calls in the thread. The founder answers replies himself.

## Not automated
Upwork, Fiverr and Contra bids stay manual: the agent drafts each proposal in the sheet, and the founder
submits it. Those platforms allow proposals only from the account owner, and the agent has no access
to them.
