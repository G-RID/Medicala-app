# Home From Hospital - AI Recovery Assistant

**A recovery companion for the first weeks after leaving hospital, for patients and the nurses who follow up with them.**

## About the project

The days after hospital discharge are a risky time. Patients go home with pages of instructions, new medicines and warning signs to watch for, often while they are tired, in pain or unsure what is normal. Problems that build slowly, like swelling that gets a little worse each day or missed doses, are easy to overlook until they become serious.

Home From Hospital turns a patient's discharge papers into a clear daily plan, checks in with them every day, and flags anything worrying early. Nurses get a list of their patients sorted by risk, so they can see at a glance who needs attention and why.

## Features

### For patients
- **Upload discharge papers.** Upload a PDF or image, and the AI reader turns it into a structured recovery plan with medicines, doses, appointments, care instructions and warning signs. Anything unclear is shown to the patient to confirm before the plan is saved.
- **Today view.** See what to take, what to do and what to watch for today, and mark each dose as taken or skipped.
- **Daily check-in.** Answer a few quick questions with buttons, sliders or free text.
- **Ask anything.** Ask questions about your own recovery. Answers come only from your own papers and plan, quote the line they used, or say "I don't know, please ask your nurse."
- **Medicine checks.** Ask "Can I take this?" and get *fine*, *check first* or *avoid*, with the official source named.
- **Urgent alerts.** If a red flag is triggered, a clear banner says exactly what to do and who to call.
- **Your data, your control.** Choose whether to share with your care team, see every access to your data, and export or delete it at any time.

### For nurses
- **Risk-sorted patient list.** Patients are sorted by a 0–100 risk score, each with a coloured level and the top reasons.
- **Recovery timeline.** See 14 days of symptoms, doses and levels on one chart.
- **Alerts.** See urgent and watch alerts, and note when a patient has been contacted.
- **Visit summary.** Print a one-page summary before a follow-up visit, with observations only and never a diagnosis.

## How safety works
- **Rules come first.** Each patient's red-flag rules come from their own discharge papers and set a minimum level: *expected*, *watch* or *urgent*. The AI may raise a level but never lower it.
- **Trends are tracked.** Slow changes over several days raise a patient to *watch* before any single message would.
- **No diagnoses.** The assistant does not diagnose, change doses or answer unrelated questions. It points the patient to their nurse instead.
- **Every answer is explained.** Every level, risk score and medicine answer shows its reasons or source.

## Project status
The project is in active development by a team of seven students. The **web app** comes first, with separate patient and nurse logins. A **Flutter mobile app** will follow and use the same backend. All development and testing use fictional patient data.

## Disclaimer
Home From Hospital is a student project. It is not a medical device and does not replace professional medical advice. In an emergency, contact your local emergency services.
