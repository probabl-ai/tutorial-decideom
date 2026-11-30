**Probabl x DecideOM · Skore agent tutorial**

# Skore agent tutorial, from a question to a model you can defend

A hands-on session to take Skore agent in hand on a real use case: a fraud classifier for card transactions. You steer, question and decide. The agent runs the experiments and keeps the trace.

**1 December 2026 · 14:00–16:00 · Remote** · 2 h, hands-on · Use case: card fraud

![Skore Hub trade-off chart of average precision against predict time for every run, with the Pareto front highlighted](img/pareto.webp)

Where you will end up. Every run of the fraud project in Skore Hub.

## Overview and agenda

*Read time · 3 min*

### By the end of the session, you will have

- Run the **classic Skore workflow** end to end: setup, data exploration, modelling decision, baseline, audit and iteration.
- Learned to **steer the agent's experimentation**: adding and challenging hypotheses, triaging ideas into a backlog, and reading the journal and `report.html` as a trace of the project.

Building a predictive model is more than writing code. AI is very good at code, but on its own it gives you a model nobody can explain and a run nobody can repeat. Skore agent runs the experiments with you and applies the scikit-learn maintainers' methodology at every step. You are still the decision-maker.

### Agenda at a glance

| Time          | Block                                                                   | Format                                                                                      |
|---------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| 14:00 – 14:15 | Introduction · 15 min                                                   | [Environment check](#before-you-start) and [methodology](#the-methodology-behind-the-agent)    |
| 14:15 – 15:45 | Hands-on use case · 1 h 30                                               | [Guided workflow](#lab-1--classic-workflow), then [exploration and comparison](#free-exploration) |
| 15:45 – 16:00 | [Wrap-up and next steps](#wrap-up-and-next-steps) · 15 min                | Group discussion                                                                            |

### The use case

You answer one question for a card issuer. Is this payment fraud, before it settles? Fraud is 1.9% of transactions, 96 in 5,003, about 1 in 52, so a model that never flags fraud is already 98.1% accurate.

| Table        | Rows  | What it holds                                                         |
|--------------|-------|-----------------------------------------------------------------------|
| transactions | 5,003 | Date, amount, merchant, chip use, city, category, and the fraud label |
| cards        | 1,870 | Brand, type, credit limit                                             |
| users        | 833   | Age, income, credit score                                             |
| mcc_codes    | 98    | Merchant-category names                                               |

They join on clean keys and cover January to June 2016.

## Before you start

*14:00 – 14:05 · 5 min*

### Join Skore Hub

Open the invitation and create an account if you don't have one.

[Open the Skore Hub invitation →](https://api.skore.probabl.ai/identity/invitations/123bb7d6-aab5-44b1-bb10-c46afddb5aab?success_uri=https://skore.probabl.ai/login/success)

### What you need

A laptop with a recent browser. Nothing to install locally.

### The environment, shared on the day

- A link to a hosted VS Code environment and a password.
- When prompted, enter your **first name**, then start a project. Each project is your own copy of the tutorial, so files never get mixed between participants. To try another approach from scratch, click **Change project** at the bottom left of VS Code and start a new one. Your other projects stay as they are.
- Everything is pre-installed: Python packages, the agent harness (`pi`) and the Skore extensions.
- The fraud dataset is already in `data/`.

### Starting the agent

Pi is already running in the **pi** tab, next to this guide. Click it and type your request. If you close it, open a terminal in VS Code and type `pi`.

**Language.** You can talk to the agent in French or English, whichever you prefer.

**Checkpoint:** You are logged in to Skore Hub and the agent is waiting for your instructions.

## The methodology behind the agent

*14:05 – 14:15 · 10 min*

The agent follows the same steps a senior data scientist would, and records them in a structured workspace. Before the labs, here are the parts you will interact with.

| Workspace element      | What it holds                                                                                                                                                  | Who writes it                     |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| **Journal**            | The single file to keep an eye on: data understanding, modelling decisions, and the history of every experiment run (question, motivation, pipeline, metrics). | The agent, after you confirm      |
| **Modelling decision** | Target, the question the model answers, metric and validation split. Locked once agreed, so experiments stay comparable.                                       | Agreed between you and the agent  |
| **Ideas**              | Every hypothesis worth noting: from the data exploration, from audits, from your own questions. A deliberate catch-all.                                        | The agent, and you                |
| **Backlog**            | Ideas that survived triage and are worth running.                                                                                                              | Promoted from Ideas during triage |
| **report.html**        | A readable view of the journal for humans, generated by the Skore CLI and kept in sync with the Markdown files.                                                | Generated automatically           |

### Two principles to keep in mind

- **Triage after every experiment.** Ideas accumulate quickly. Between experiments, the agent stops to sort them with you: which are promising, which are noted and set aside. Your ideas are challenged too, not taken for granted.
- **Ask the agent rather than editing files by hand.** The Markdown files are for the agent, the HTML report is for you. Asking the agent keeps both in sync. If you do edit a file directly, the agent picks up the change at the next triage.

## Lab 1 — Classic workflow

*14:15 – 15:00 · 45 min*

The agent leads the workflow. Your job is to steer it, question it and make the decisions. Suggested prompts are given for each step. In your own words is fine.

### Step 1 — Setup

*14:15 · about 5 min*

One sentence of intent starts the run. The agent reads the folder first and finds only data, with no Python project, no package and no git. Setup comes before any model code.

*Prompt to Skore agent*

```
Help me build a fraud classifier for the data in data/.
```

#### The agent asks

| Question               | Recommended                                                 | In the demo       |
|------------------------|-------------------------------------------------------------|-------------------|
| Setup pieces           | Python environment, workspace layout, editable install, git | All four          |
| Manage the environment | Yes, the agent installs what a stage needs                  | Yes               |
| Package name           | `fraud_detection`, from the folder name                     | `fraud_detection` |
| Auto-commit            | On, each finished stage is committed                        | On                |
| Snapshot               | Yes, commit the data as it is before setup                  | Yes               |

Answer them as you would on a real project.

#### What you should get

- A first git commit of the folder as it was, so you can always go back.
- The standard workspace, with `journal/`, `experiments/`, `audit/`, `data_analysis/`, `tests/` and the `src/fraud_detection/` package.
- Every choice saved in `.skore`. The journal exists and starts empty.

**Checkpoint:** The workspace is created and the journal exists.

### Step 2 — Explore

*14:20 · about 10 min*

Let the agent run its exploratory analysis, then dig into what matters to you. Its findings decide the framing in the next step, so this is where most mistakes are avoided.

*Agent output*

```
5,003 transactions · 13 columns · 2016-01 → 2016-06
is_fraud  1 on 96 rows (1.92%)
zip null on 93.8% of frauds vs 12.8% of legitimate rows
```

#### Questions to ask

*Prompts to Skore agent*

```
What are the main data quality issues in these four tables?
zip is blank on 94% of frauds. Is that a signal, or the labelling leaking in?
Does the fraud rate change over time? Check January to June 2016 month by month.
Which variables look most related to fraud? Any risk of leakage?
Which variables would a fraud analyst use as rules? For each, is it explainable, and could it be a proxy for something sensitive, like age or income?
```

On this data, the fraud rate is not flat. It peaks in February at 2.4% and falls to 1.4% in June. A blank `zip`, a blank `merchant_state` and an online payment go together: 94% of frauds are online payments, against 12% of legitimate ones. The agent flags both for framing.

#### Bring in the research literature

Card fraud is a well-studied topic. During exploration, the agent asks whether you have a relevant paper to share. Give it the link, or ask for automatic research. It uses the paper to propose risk factors, derived features or analyses worth checking in the data, and keeps a trace of it, the reference and what it drew from it, in the journal and in `report.html`.

*Prompt to Skore agent*

```
Do our data confirm or contradict the paper's main findings? Show me the analysis.
```

The agent checks the paper's claims against the data rather than taking them at face value. Findings that do not hold on this dataset are recorded as such. On this data, frauds are larger, with a median of \$104.48 against \$27.88, and 128 payments share their timestamp with another one.

**Tip.** Plain-language plot requests become notebook cells, and the agent reads its own figure before it writes the conclusion. Open `report.html` to see the exploration before you move on.

**Checkpoint:** A Data understanding section in the journal, including how fraud changes over time, and an EDA tab in `report.html`. If you shared a paper, it is referenced there, and its hypotheses appear in the ideas with their source.

### Step 3 — Frame the modelling decision

*14:30 · about 5 min*

The agent proposes a target, metric and validation strategy. This is where your business knowledge counts most. Every later experiment reuses these decisions, so this is where you set the rules of the game.

![VS Code with the project site open and Skore agent asking the framing questions about the fraud classifier](img/frame-vscode.webp)

The agent asks the framing questions in your editor.

#### The agent asks

| Question                                             | Recommended                                                                        | In the demo         |
|------------------------------------------------------|------------------------------------------------------------------------------------|---------------------|
| What is the output judged on                         | Probabilities, ranked or thresholded later                                         | Probabilities       |
| How a new transaction arrives                        | Time. Train on the past, score later transactions, with a gap for labels to settle | Time                |
| Use `zip`, `merchant_state` and `errors` as features | Exclude until their provenance is confirmed                                        | Exclude             |
| Metric                                               | Average precision, which focuses on the rare fraud class                           | Average precision   |
| Baseline                                             | Logistic regression on parsed transaction fields                                   | Logistic regression |
| Time-ordered refits                                  | 5                                                                                  | 5                   |

#### Questions to ask

*Prompts to Skore agent*

```
Why average precision rather than ROC AUC for this problem?
Transactions arrive over time. Should cross-validation respect time order too?
```

**Try this.** Propose accuracy as the metric and see how the agent responds. With 1.9% fraud, a model that always answers "not fraud" scores 98.1%. The agent should flag the problem and recommend alternatives.

**Why time order matters.** A random split looks great offline and fails in production. On this data, a shuffled split scores the baseline at average precision 0.431, where the time-ordered split scores 0.367.

**Checkpoint:** The modelling decision is recorded and locked in the journal: time-ordered splits, average precision and the logistic baseline.

### Step 4 — Baseline

*14:35 · about 5 min*

The agent builds a simple, explainable baseline, here a logistic regression. Each experiment passes the same gates. You approve a design note, the agent builds the pipeline and runs a smoke test, then it evaluates the model on the locked folds. Nothing runs at full scale until you have approved the design.

#### The agent asks

| Question                                                                                                                                                   | Recommended                           | In the demo |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|-------------|
| Approve the baseline design note. Logistic regression on six fields (amount, use_chip, mcc, merchant_id, merchant_city, hour), scored by average precision | Approve                               | Approve     |
| The smoke test is green. Run the full evaluation on 5,003 transactions                                                                                     | Evaluate                              | Evaluate    |
| Where to store the reports. Local, Skore Hub or MLflow                                                                                                     | Skore Hub, for the shared leaderboard | Local       |

*Agent output*

```
average precision 0.367 ± 0.067 · ROC AUC 0.959 · accuracy 0.980
fraud recall 0.063 at 0.5
→ reports/ · id of your report
```

The baseline ranks frauds 19 times better than chance (the base rate is 0.019), but flags only 6% of them at the default 0.5 cutoff. Every later model has to beat it.

Numbers from a scikit-learn run of the same baseline on this data, with five time-ordered folds. Your run with the agent will differ slightly.

**Checkpoint:** A first experiment in the journal history, with its design note, its metrics and a Skore report ID.

### Step 5 — Audit and triage

*14:40 · about 10 min*

After the baseline, the agent audits the experiment. It reads the report back without changing it and runs Skore's checks on it. The audit gives you two things. The checks, which flag issues and tips on the report. And the ideas, questions for the next experiments, each traced to the check or the design note it came from.

![The Checks section of the project site for 01_baseline_logistic, with two issues, SKD002 potential underfitting and SKD004 high class imbalance](img/audit-checks.webp)

The checks for the baseline, opened from `report.html`. See the [full list of the 16 checks](https://docs.skore.probabl.ai/stable/user_guide/automated_checks.html).

![The Ideas table on the project site, with each question, its status, its experiment and its source check](img/audit-ideas.webp)

Ideas raised by the audit, each traced to its source.

On the fraud baseline the audit raised six ideas. Try a boosted learner, add card and client context, set the cutoff for an alert budget, scale the coefficients, tune `C`, and check how stable the score is from January to June.

#### Questions to ask

*Prompts to Skore agent*

```
How much does the model rely on merchant_city? Would it hold up without it?
Add an idea: test a gradient-boosted model with card and client context.
Let's triage the ideas. Which ones are worth running first, and why?
```

#### Triage

| Your choice | What happens                                                                                      |
|-------------|---------------------------------------------------------------------------------------------------|
| Promote     | The idea moves to the backlog and becomes a candidate for the next experiment                     |
| Set aside   | The idea stays in the list with the status `aside` and a reason, so you can come back to it later |
| Drop        | The idea is discarded                                                                             |

![The Backlog table on the project site, with numbered items and their source](img/audit-backlog.webp)

The backlog on the project site.

**Checkpoint:** A handful of ideas promoted to the backlog, others noted and set aside with a reason.

### Step 6 — Iterate and compare

*14:50 · about 7 min*

Run one or two backlog items and compare them with the baseline.

*Prompt to Skore agent*

```
Run the top backlog item and compare it with the baseline.
```

To go faster, let the agent run several backlog items side by side. Each one keeps every gate, from design note to audit, journal and commit.

*Prompt to Skore agent*

```
Draft the design notes for the backlog items, then run and evaluate them in parallel. Accept the recommended options.
```

**Tip.** Shut your laptop—your cloud agent keeps working on long tasks while you’re offline. Start Skore agent from the agents tab on Skore Hub, and the full evaluation keeps running in the cloud. You can access your agent from your phone, so it’s always with you. Give it a task, and it keeps working—even when you step away.

![Skore Hub agents tab, with Skore Agent running in the cloud and closing an audit on the fraud model](img/cloud-agent.webp)

Skore agent running in the cloud, from the agents tab on Skore Hub.

#### Compare the runs

Every experiment is scored on the same folds and the same metric, so you compare them at a glance. Open `report.html` to review the history side by side, or Skore Hub to see what the whole team tried.

![Skore Hub reports page with the Pareto front of average precision against predict time, and the table of experiments](img/compare-hub.webp)

Skore Hub, the fraud project. Average precision against predict time, with the best trade-offs on the dashed front.

##### Example · on this data

| Experiment           | What changed                      | Average precision |
|----------------------|-----------------------------------|-------------------|
| 01_baseline_logistic | Logistic regression, six fields   | 0.367 ± 0.067     |
| 02_hgb_learner       | HistGradientBoosting, same fields | 0.679 ± 0.074     |

Scikit-learn run on this data, five time-ordered folds.

Your scores depend on your choices, so they will differ. When a run stands out, check three things before you pick it.

- It beats the others by more than the noise. On this data the boosted model's score moves by ±0.074 from one fold to the next, so judge each change against that spread, and over several seeds.
- It runs where you can deploy it. A hosted model such as TabPFN may score higher, but the data leaves your infrastructure. That is a governance decision, not only a score.
- Its audit has no open issue.

**Never locked in.** Each experiment can also be exported as a notebook, so the work is never locked inside the workflow.

**Checkpoint:** At least one iteration beyond the baseline, compared on the locked metric.

### Step 7 — Share and reproduce

*14:57 · about 3 min*

Every report has an ID. Give it to a colleague and they load the same run, with its metrics, its pipeline and its checks.

![A report open in Skore Hub, with Copy ID and Copy snippet buttons next to Report ID and Get report, and the split selector chart](img/share-hub.webp)

A report open in Skore Hub. Copy ID gives your colleague the report ID, and Copy snippet gives them the code to load it.

Auto-commit was on, so each stage is also a git commit. Any run can be checked out and evaluated again. For the full story behind a run, point your colleague to `report.html` and `journal/JOURNAL.md`.

**Checkpoint:** You opened a report on Skore Hub and reloaded one report by its ID.

## Free exploration

*15:00 – 15:45 · 45 min*

Start by adding a business metric and comparing TabICL with your other candidates, then explore whatever interests you most. Some suggestions.

- **A custom business metric.** Describe what a decision costs and ask the agent to build a metric for it, then register it with [`report.metrics.add()`](https://docs.skore.probabl.ai/0.29/reference/api/skore.CrossValidationReport.metrics.add.html). Or try a metric that breaks on this data, accuracy at 1.9% fraud, and see how it is challenged.
- **Your own checks** with [`report.checks.add()`](https://docs.skore.probabl.ai/0.29/reference/api/skore.CrossValidationReport.checks.add.html). Ask the agent to add one and rerun the audit.
- **Tabular foundation models.** Ask the agent to try TabICL on the same time windows and with the same checks as every other run. If time allows, also try TabPFN.
- **Setting the alert cutoff.** Ask the agent to use your Lab 1 model to rank payments for manual review within an alert budget. What can this ranking tell us, and what can't it? A high score flags a payment for review, it does not prove fraud.

**Tip · a business metric for fraud.** The scikit-learn example [Post-tuning the decision threshold for cost-sensitive learning](https://scikit-learn.org/stable/auto_examples/model_selection/plot_cost_sensitive_learning.html) scores each decision in euros. Refusing a fraud gains 50, accepting a fraud loses its amount, refusing a legitimate payment costs 5, and accepting one earns 2% of its amount.

*Python · adapted from the scikit-learn example*

```python
def business_metric(y_true, y_pred, amount):
    fraud_refused = ((y_true == 1) & (y_pred == 1)).sum() * 50
    fraud_accepted = -amount[(y_true == 1) & (y_pred == 0)].sum()
    legit_refused = ((y_true == 0) & (y_pred == 1)).sum() * -5
    legit_accepted = (amount[(y_true == 0) & (y_pred == 0)] * 0.02).sum()
    return fraud_refused + fraud_accepted + legit_refused + legit_accepted
```

## Wrap-up and next steps

*15:45 – 16:00 · 15 min*

- What worked, what was missing, what you would need to use this on your own projects.
- Fraud labels arrive late, after chargebacks. How long a gap should the split leave, and what would make the labels more reliable?
- How often would you refit this model in production, and what would trigger it?
- Going further: how Probabl can support DecideOM in adapting the agent to your own methods (for example, starting a project from an ML use-case "ID card"), working alongside your engineers so the know-how stays with your team.

### Go further

- [Automated checks in the Skore docs](https://docs.skore.probabl.ai/stable/user_guide/automated_checks.html), the full list of the 16 checks
- [Post-tuning the decision threshold for cost-sensitive learning](https://scikit-learn.org/stable/auto_examples/model_selection/plot_cost_sensitive_learning.html), the scikit-learn example behind the fraud business metric
- [Skolar, Tabular Foundation Models track](https://skolar.probabl.ai/), hands-on with TabICL


---

*Build reliable tabular AI models faster.*\
*Probabl. The Tabular AI Company.*
