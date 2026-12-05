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
| [`01_rough_notes.txt`](01_rough_notes.txt) | Messy first notes for the study idea | Steps 2–3 |
| [`02_project_instructions.txt`](02_project_instructions.txt) | Standing instructions that make Claude act as a careful research assistant | Step 1 |
| [`03_ama_citation_rules.md`](03_ama_citation_rules.md) | A short summary of the AMA citation rules Claude should follow | Steps 1, 4, 6 |
| [`04_dev_survey_SIMULATED.csv`](04_dev_survey_SIMULATED.csv) | A simulated survey of 240 developers, with some problems hidden in it | Step 5 |
| [`04_data_dictionary.md`](04_data_dictionary.md) | What each survey column means | Step 5 |
| [`06_flawed_references.md`](06_flawed_references.md) | A reference list with deliberate errors | Step 6 |

## The demo, step by step

| Step | What you do | What it shows |
|:-:|---|---|
| 1 | Create a Project and add `02_project_instructions.txt` and `03_ama_citation_rules.md` | **Reusable instructions:** set Claude up once for your work |
| 2 | Turn `01_rough_notes.txt` into a study plan | **Rough notes → organized plan**, with open decisions for the investigator |
| 3 | Start vague, refine, then ask Claude to push back | **Prompt engineering** |
| 4 | Search PubMed and summarize what's known | **Literature search**, and when to use other tools |
| 5 | Check and analyze the survey data | **Checking output:** find data problems, then verify a number |
| 6 | Check the reference list | **Checking output:** catch bad citations |

Use **Claude Edu** (white icon, red WashU shield) for all of it.

### Step 1 · Set Claude up for your work
Create a Project named **Developer fatigue study**. Paste `02_project_instructions.txt` into the Project instructions,
and add `03_ama_citation_rules.md` to the Project files. Do every other step in a chat inside this Project.

### Step 2 · Rough notes → study plan
Attach `01_rough_notes.txt`:
```
These are my rough notes for a study. Turn them into an organized study plan:
a protocol outline, recruitment considerations, and a table of open decisions
I still need to make, with options for each.
```
Look for: does it flag that the manager is running the survey, that the goal is biased, and that there's no primary outcome?

### Step 3 · Vague → refined → push back
Start vague:
```
Help me study AI and burnout.
```
Then refine:
```
I'm planning a survey of 40–60 developers in a university IT organization about
whether AI coding agents affect burnout, code-review habits, and motivation.
Suggest a primary outcome and two validated scales to measure it, in a short table.
```
Then ask it to push back:
```
Now question my assumptions. What are the weakest parts of this study design,
and what would a skeptical reviewer say?
```

### Step 4 · Literature search
Turn on the **PubMed** connector (or web search):
```
Find 4–6 peer-reviewed studies on burnout or cognitive load from AI tools in
knowledge work. Give AMA-style references with PMID and DOI, a one-line finding
for each, and tell me where another database would be better.
```
Open every link. Claude is good for getting oriented, but it isn't a systematic review. For software engineering
research, also search arXiv or the ACM Digital Library. For a full review, work with a librarian.

### Step 5 · Check, then analyze, the data
Attach `04_dev_survey_SIMULATED.csv` and `04_data_dictionary.md`:
```
Before any analysis, check this data for problems: duplicates, test rows,
impossible values, inconsistent labels, and blanks. List each problem with a row
count and a proposed fix. Don't change anything yet.
```
Then:
```
Apply the fixes. Compare none, light, and heavy AI agent users on review hours,
exhaustion, motivation, and trust in AI code. What does this data show, and
what can't it show?
```
Then check one number a second way:
```
Recompute the mean exhaustion for heavy users a different way and show your work.
```

### Step 6 · Check the references
Attach `06_flawed_references.md`:
```
Check each reference against PubMed. For each one, say whether the authors,
title, journal, year, PMID, and DOI match a real paper, and whether it follows
the AMA rules in this project. Flag anything you can't verify.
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
