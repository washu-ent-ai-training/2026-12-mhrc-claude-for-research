<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">Putting Claude to Work for Your Research</h1>

<p align="center">
  <b>Demo materials</b> from the mHRC Seminar<br>
  <i>Your Research Workflow Called. AI Can Help! Part 2: Putting Claude to Work for Your Research</i><br>
  December 9, 2026 · 12:00–1:00 pm CT<br><br>
  Hosted by the <b>mHealth Research Core (MHRC)</b>, Institute of Clinical and Translational Sciences (ICTS)<br>
  Presented by <b>Steve Sparks</b>, Director &amp; AI Platform Architect, WashU IT Enterprise AI
</p>

> [!IMPORTANT]
> **This repository is temporary and read-only.** It will be removed on **March 1, 2027**. If you want to keep the
> materials, [download a ZIP](../../archive/refs/heads/main.zip) before then.

---

## What this is

These are the files used in the live demo, so you can repeat it yourself with your WashU Claude account. The demo
follows one made-up research idea from start to finish: **do AI coding agents make software developers more or less
burned out?**

**Everything here is simulated or written for this demo.** There are no real people, and there's no protected health
information. The study idea, teams, and survey responses are fictional and don't describe any real WashU group; any
resemblance is coincidental. The reference list deliberately mixes real papers with errors and one invented
citation, so don't cite anything from it.

## The files

| File | What it is | Used in |
|---|---|---|
| [`02_project_instructions.txt`](02_project_instructions.txt) | Standing instructions that make Claude act as a careful research assistant | Project setup |
| [`03_ama_citation_rules.md`](03_ama_citation_rules.md) | A short summary of the AMA citation rules Claude should follow | Project setup |
| [`01_rough_notes.txt`](01_rough_notes.txt) | Messy first notes for the study idea | Step 2 |
| [`04_dev_survey_SIMULATED.csv`](04_dev_survey_SIMULATED.csv) | A simulated survey of 240 developers, with some problems hidden in it | Step 5 |
| [`04_data_dictionary.md`](04_data_dictionary.md) | What each survey column means | Step 5 |
| [`06_flawed_references.md`](06_flawed_references.md) | A reference list with deliberate errors | Step 6 |

## The demo, step by step

| Step | What you do | What it shows |
|:-:|---|---|
| Setup | Create a Project with the instructions and citation rules | **Reusable instructions:** set Claude up once for your work |
| 1 | Tour the Project and start a chat in it | Where reusable instructions and files live |
| 2 | Turn rough notes into a study plan: vague, refined, then push back | **Prompt engineering** |
| 3 | Search PubMed and write an evidence brief | **Literature search**, and when to use other tools |
| 4 | Save the plan and brief to the Project, then use them in a new chat | **Projects** as shared memory |
| 5 | Check and analyze the survey data in Claude Code | **Working with data** on your computer |
| 6 | Critique the plan, check the references, recompute a number | **Checking output** |

Use **Claude Edu** (white icon, red WashU shield) for all of it.

### Setup · Create the Project

*What this is for: giving Claude a reusable briefing, so every chat starts with your study's rules.*
1. In Claude, open **Projects** in the sidebar and click **New project**. A **Create a project** box opens.
2. **What are you working on?** Copy the project name (no period at the end):
   ```text
   Developer Well-Being Study (demo)
   ```
3. **What are you trying to achieve?** Paste:
   ```text
   Plan and analyze a practice study on whether AI coding agents affect software developers' burnout, code-review habits, and motivation. Simulated data only; for the mHRC seminar demo.
   ```
4. **Visibility:** leave it on **Private**. (Public projects are turned off at WashU.)
5. Click **Create project**.
6. In the new project, open the project **instructions** and paste the contents of `02_project_instructions.txt`.
   This is separate from the description in step 3: the instructions are what every chat follows.
7. Drag `03_ama_citation_rules.md` into the project's **files**.

### Step 1 · Tour the Project

*What this is for: showing how a Project gives every chat the same instructions and files.*
Look at the instructions (a reusable briefing every chat in the Project follows) and the citation rules file
(reference material Claude can use). Start a new chat inside the Project.

### Step 2 · Rough notes to study plan

*What this is for: prompt engineering, and how context and push-back turn rough notes into a usable plan.*
Three prompts in the same chat show how the output changes as the request gets better.

**2a, vague** (paste the contents of `01_rough_notes.txt` where marked):
```text
Turn these notes into a study plan.

[paste 01_rough_notes.txt here]
```

**2b, refined:**
```text
Let's try again with more direction. I'm a researcher new to this area, and this plan is for a faculty advisor who will judge whether it's ready for IRB review.

Write the study plan with exactly three sections:
1. Protocol outline: research question, design, participants, measures, and analysis.
2. Recruitment considerations: who, how, consent, and anything that could pressure people to take part.
3. Open decisions: choices I still need to make, each with the options and their tradeoffs.

Keep it under one page.
```

**2c, push back:**
```text
Before you revise anything, push back on me. Ask me up to 5 questions you need answered, and list the 3 weakest assumptions in my notes, including any ethical problems. Be direct.
```

Then answer two of its questions, for example:
```text
1. This is internal quality improvement for now, but it might become research later.
2. The primary outcome should be work exhaustion. Now revise the plan.
```

### Step 3 · PubMed evidence brief

*What this is for: scoping the literature with PubMed, and knowing when another tool is better.*
Turn on the **PubMed** connector. In the same chat:
```text
Using PubMed, find evidence that could inform this study. Search for:
1. Burnout, fatigue, motivation, and well-being in software developers or IT workers, including remote work and isolation.
2. How people rely on or check AI-generated work (automation bias, overreliance).
3. AI tools and workload in other professions, such as clinicians reviewing AI-written notes.

Exclude papers by authors affiliated with Washington University in St. Louis.

Write a one-page evidence brief: a one-sentence answer first, then short sections by theme, then numbered AMA references with PMIDs and DOIs. Say plainly where the evidence is thin, and tell me which questions PubMed can't answer and which databases would.
```
PubMed covers health and behavioral science but barely covers software engineering; that research is on arXiv and in
the ACM Digital Library. Claude with PubMed is good for scoping. For a systematic review, start with a Becker Library
librarian.

### Step 4 · Save to the Project and use it

*What this is for: reusing work, so a new chat picks up the study without re-explaining it.*
1. Copy the revised study plan from Step 2 and add it to the Project's files as pasted text with this name:
   ```text
   study_plan
   ```
2. Do the same with the evidence brief from Step 3, with this name:
   ```text
   evidence_brief
   ```
3. Start a **new chat inside the Project**:
```text
Draft a short recruitment email for this study, inviting developers to take the survey. Follow our project rules and the study plan.
```
You didn't re-explain anything: the study, the consent concerns, and the rules live in the Project.

### Step 5 · Analyze the data in Claude Code

*What this is for: checking data quality first, then getting an analysis script you can rerun.*
Open **Claude Code on the web** at [claude.ai/code](https://claude.ai/code), choose this repository
(`washu-ent-ai-training/2026-12-mhrc-claude-for-research`), and start a session. It runs in a secure cloud copy of
the repository, which already includes `04_dev_survey_SIMULATED.csv` and `04_data_dictionary.md`.
(Or start Claude Code on your computer in a folder with those two files. No Claude Code? Attach both files to a chat
in the Project instead.)
```text
Read the data dictionary, then look at 04_dev_survey_SIMULATED.csv. Tell me what's in it and list every data quality problem you find, with row counts. Don't change anything yet.
```
Then:
```text
Clean the data based on those problems and explain each fix. Then compare heavy, light, and no agent users on review hours, exhaustion, motivation, and trust in AI code. Make one clear chart, and save the cleaning and analysis as a script I can rerun. Remind me what this data can and can't show.
```

### Step 6 · Check the output

*What this is for: catching errors, fabricated citations, and wrong numbers before you trust the output.*
**Check 1, fresh-chat critique.** Open a new chat **outside** the Project so it has no context. Paste this, then the
study plan from Step 2:
```text
You are a skeptical methodologist reviewing a study plan you did not write. List its errors, unsupported claims, ethical risks, and weak assumptions. Be specific and blunt. Do not rewrite it.

[paste the study plan here]
```

**Check 2, citation check.** Back in the Project, paste this and the contents of `06_flawed_references.md`:
```text
Check each reference below. Look up every PMID in PubMed and confirm the title, first author, year, and journal match. Also check AMA style against our citation rules. Report the results in a table: reference number, status (correct, error, or not found), and what's wrong.

[paste 06_flawed_references.md here]
```

**Check 3, recompute a number.** In the same Claude Code session (or chat):
```text
Recompute the average exhaustion score for heavy agent users a different way, without reusing your earlier code, and tell me whether it matches.
```

## Before you trust any output

- **Check the sources.** Open the links. Make sure each PMID leads to the paper cited.
- **Check the numbers.** Ask for them to be computed a second way.
- **Check the reasoning.** Ask what the result doesn't show.
- **You decide.** Claude organizes and drafts; the research decisions are yours.

## Which Claude to use

| | Workspace | Use it for |
|:-:|---|---|
| 🟩 | **Claude Edu** | Everything *except* patient or participant health information. This demo uses Claude Edu. |
| 🟥 | **Claude Secure** | PHI, at the minimum necessary, under WashU's HIPAA agreement |

Your IRB protocol or data use agreement still applies. If you think patient information was entered into an
unapproved AI tool, contact the HIPAA Privacy Office.

## About

- **Read-only, for WashU internal use.** WashU faculty, staff, and students may download a copy to experiment; see [LICENSE](LICENSE).
- **Available until March 1, 2027.**
- **For education only.** The study idea, data, and references were written for teaching.
  Nothing here is medical, statistical, or regulatory advice.

<p align="center"><sub>mHealth Research Core · Institute of Clinical and Translational Sciences · WashU IT Enterprise AI<br>Washington University in St. Louis<br>For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
