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
| 2 | Turn rough notes into a study plan: Claude asks first, then you refine | **Prompt engineering** |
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

*What this is for: prompt engineering, and how clear instructions and context turn rough notes into a usable plan.*
Prompts in the same chat show how the output changes as the request gets better. The Project instructions tell Claude to ask before guessing, so Prompt 2a usually gets questions back, not a plan. That's the point: it pushes back before you ask.

**2a, rough notes** (the notes from `01_rough_notes.txt` are included, so one copy does it):
```text
Turn these notes into a study plan.

dev fatigue + AI agents - study idea (rough!!)

most of our developers use AI coding agents now (claude code, copilot agents etc). feels like people are tired in a different way. less typing, way more reviewing. some folks love it, some seem burned out.

main q: are agentic AI tools making developers more burned out or less?? also why do some devs skip reviewing AI-written changes. motivation too - do people still like their jobs

who: developers in our IT org, maybe 40-60 people? could add student workers

measure: burnout (some scale), how many pull requests they review, time spent reviewing, do they trust AI code, motivation

compare heavy AI users vs light users

data: pull PR data from github + a survey

worried about:
- people wont be honest if their manager is running the survey
- some teams dont use AI at all
- how do you even measure fatigue
- review load is different by team

goal: show AI agents reduce burnout so we can justify more licenses
```

Claude usually answers with up to three questions, and often flags the conflict between the open question and the
"justify more licenses" goal, the manager running the survey, and the privacy of linking PR data. If it writes a plan
instead, that's fine: continue anyway.

**Answer its questions** (this covers the usual ones):
```text
1. This feeds a decision about renewing our AI coding agent licenses. Yes, I'd report the results whatever we find.
2. It's internal quality improvement for now, but it might become research later, so plan as if it will go to IRB. Someone outside my management chain will run the survey, and PR data will use anonymous IDs only. Leave student workers out for now.
3. One survey now, with an optional follow-up in 3 months. There's no baseline from before adoption.
The primary outcome should be work exhaustion. Now write the plan.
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

**2c, push back (optional, if time allows):**
```text
Push back on this plan. List the 3 weakest assumptions still in it, including any ethical problems, then revise the plan to fix them. Be direct.
```

**2d, share it (optional; pick one).** Claude makes a real file you can download. File creation must be on
(**Settings > Capabilities > Code execution and file creation**).

For your advisor:
```text
Turn the study plan into a two-page PDF I can email to my faculty advisor. Include a title, today's date, the three sections, and a short "Questions for you" list at the end. Plain, professional formatting.
```

For your project group:
```text
Turn the study plan into a 6-slide PowerPoint I can present to my project group: title, research question, design and measures, recruitment and consent, open decisions, and next steps. A few bullets per slide, with speaker notes.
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
Open **Claude Code** at [claude.ai/code](https://claude.ai/code) (or the **Code** tab in the Claude desktop app), choose this repository
(`washu-ent-ai-training/2026-12-mhrc-claude-for-research`), and start a session. It runs in a secure cloud copy of
the repository, which already includes `04_dev_survey_SIMULATED.csv` and `04_data_dictionary.md`.
(Or start Claude Code on your computer in a folder with those two files. No Claude Code? Attach both files to a chat
in the Project instead.)
```text
In the repo washu-ent-ai-training/2026-12-mhrc-claude-for-research, read 04_data_dictionary.md, then look at 04_dev_survey_SIMULATED.csv. Tell me what's in it and list every data quality problem you find, with row counts. Don't change anything yet.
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

[paste Claude's revised study plan from Step 2 here]
```

**Check 2, citation check.** Back in the Project, paste this (the references from `06_flawed_references.md` are included):
```text
Check each reference below. Look up every PMID in PubMed and confirm the title, first author, year, and journal match. Also check AMA style against our citation rules. Report the results in a table: reference number, status (correct, error, or not found), and what's wrong.

1. Dratsch T, Chen X, Rezazade Mehrizi M, et al. Automation bias in mammography: the impact of artificial intelligence BI-RADS suggestions on reader performance. Radiology. 2023;307(4):e222176. PMID 37129490. doi:10.1148/radiol.222176
2. Bhattacharyya M, Miller VM, Bhattacharyya D, Miller LE. High rates of fabricated and inaccurate references in ChatGPT-generated medical content. Cureus. 2021;15(5):e39238. PMID 37337480. doi:10.7759/cureus.39238
3. Chelli M, Descamps J, Lavoué V, et al. Hallucination rates and reference accuracy of ChatGPT and Bard for systematic reviews: comparative analysis. J Med Internet Res. 2024;26:e53164. PMID 38776131. doi:10.2196/53164
4. Hartley JM, Osei K, Brandt L. Cognitive fatigue in software engineers using autonomous coding agents: a prospective cohort study. J Occup Health Psychol. 2025;30(2):114-127. PMID 40112358. doi:10.1037/ocp0000412
5. Meo AS, Shaikh N, Meo SA. Assessing the accuracy and efficiency of Chat GPT-4 Omni (GPT-4o) in biomedical statistics: comparative study with traditional tools. Saudi Med J. 2024;45(12):1383-1390. PMID 39658118. doi:10.15537/smj.2024.45.12.20240454
6. Ralph P, Baltes S, Adisaputri G, Torkar R, Kovalenko V, Kalinowski M, Novielli N, Yoo S. Pandemic Programming: How COVID-19 Affects Software Developers and How Their Organizations Can Help. Empirical Software Engineering. 2020; 25: 4927–4961. PMID 32952438. doi:10.1007/s10664-020-09875-y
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
