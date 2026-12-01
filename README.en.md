**[TÜRKÇE OKUMAK İÇİN TIKLAYIN](README.md)**

<img src="Gorseller/Visuals/sozumsoz-logo.svg" width="88" alt="SözümSöz app icon">

# SözümSöz (My Word Is My Bond)

**Before opening an app, choose how long you want to stay. When you finish, see whether you kept your promise.**

Samsung Innovation Campus AI · Cohort 18 · Capstone Group 5

Çağan Erdem Üstündağ and Begüm Somay · Instructor Eda Nur Saruhan

[**Open the live demo**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) · [Final presentation](Sunum/Presentation/S%C3%B6z%C3%BCmS%C3%B6z_Sunum.pdf) · [Download HTML](https://raw.githubusercontent.com/edasaruhan/SIC_AI_18_Capstone_Group_5/main/Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.html) · [QR code](Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png)

<a href="https://sozum-soz-demo.roanseahorse32.chatgpt.site/"><img src="Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png" width="112" alt="Live demo QR code"></a>

[Product and quick start](#what-is-sözümsöz) · [Working systems](#sözümsöz-features) · [Model and verification](#verification-and-pilot-results) · [Surveys and pilot study](#surveys-and-pilot-study)

## What is SözümSöz?

**“I’ll just check for two minutes.” How long do those two minutes usually last?** SözümSöz is an AI-powered digital wellbeing prototype that lets you choose a duration when opening an app and see how that decision played out when the session ends.

### The problem and our objective

In Türkiye, internet users aged 16 and over spend an average of **4 hours and 4 minutes** a day accessing the internet on mobile phones. We focused on a familiar moment within that time. We open an app for a quick check and stay longer than planned. Our goal is to help people set their own limit and make a deliberate choice about continuing. [We Are Social and Meltwater, Digital 2025, GWI data](https://wearesocial.com/wp-content/uploads/2025/02/GDR-2025-v2.pdf#page=81)

We ran a **baseline survey with 23 university students**. Of the 19 who planned a duration, **15** said they often or always went over it. **14 of 23** preferred a reminder before time ran out and wanted to decide for themselves whether to continue. These two findings shaped the time promise and the choice to continue.

### Our solution

**You choose the duration. SözümSöz helps you recognise when it might be worth pausing.** As you open an app, the model estimates the chance of keeping the promise for the duration you chose. A reminder appears when appropriate. At the end, you compare the actual session time with your promise and see your progress through your tree, badges, and summaries. In the same flow, the **Hook Score** describes the app’s attention-retaining design, while the **personal estimate** explains your time decision for that session.

## How do you use it? Live demo

[**Open the demo in your browser**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) and try this flow.

1. Open the live demo or open the HTML file in your browser.
2. Pick an app such as Instagram and choose how long you want to stay.
3. Review the Hook Score and time prediction, then start your promise.
4. End the session and review the outcome and your progress in Profile.

Open the tutorial on your first visit. The web demo simulates app sessions within the prototype.

![Decision flow](Gorseller/Visuals/decision-flow.png)

### Demo at a glance

![Screenshots of the time promise, session outcome, and Kintsugi tree](Gorseller/Visuals/readme-demo-preview.png)

From left to right, choose a duration, review the session outcome, and see the Kintsugi tree in your profile. These are product screenshots from our final presentation.

## SözümSöz features

| Feature | What it does |
|---|---|
| **Time promise and reminder** | Choose a duration, see your estimate, and reconsider your choice when an appropriate reminder appears. |
| **Hook Score** | An app score for attention-retaining design features such as infinite scroll. |
| **Kintsugi tree, badges and friends** | See progress in your tree and badges. The Friends screen illustrates peer support with sample profiles. |
| **Break Bank** | Choose a short break with breathing, movement, or nature sounds. |
| **Coach and statistics** | Use suggested questions, history-based guidance, tasks, and summaries. |
| **Evidence panel** | Recalculate ROC-AUC, Brier, and ECE in your browser using 24 simulated sample records. |

### Working systems in the demo

| System | How can you try it? |
|---|---|
| **LightGBM and duration recommendation** | Pick an app and compare several durations. Your browser estimates the chance of keeping a promise using the selected duration and session history. |
| **Timer, reminder, and log** | Start a promise, watch the timer, and end the session. Review the outcome under Status and History. The web demo simulates the target app session inside the prototype. |
| **Progress and breaks** | Open Profile to see the tree and badges. Choose a breathing or movement break in Break Bank. The Friends screen uses sample profiles. |
| **Coach** | Pick a suggested question. The default demo uses template responses. Live connectivity is optional. |
| **Evidence panel** | Under Evidence, select **Load sample rows**. The browser calculates ROC-AUC, Brier, and ECE for 24 simulated rows. |

## Architecture and model

We trained our LightGBM model on simulated time promises derived from LSApp usage events. The source data includes 292 users, 87 apps, and 3,658,589 events. We bundled the model trees and JavaScript evaluator into a single HTML file. Predictions use the selected duration and local session history.

![System architecture](Gorseller/Visuals/architecture.png)

## Verification and pilot results

We tested SözümSöz with **284 automated checks, including 233 verification tests**. For example, we compared the outputs of the Python model and browser JavaScript evaluator on the same inputs.

| Offline model measure | Result |
|---|---:|
| Chronological test ROC-AUC (95% confidence interval) | 0.6383 [0.6304–0.6469] |
| Grouped cross-validation (median ROC-AUC) | 0.610 |
| Cold-start ROC-AUC | 0.5961 |
| ECE / Brier | 0.0165 / 0.2353 |

In offline replay, our reminder policy alerted on 12.3% of sessions, caught 24.5% of overruns, and achieved 96.9% precision.

![Model and reminder metrics](Gorseller/Visuals/model-metrics.png)

### Pilot and impact

Our pilot looked at two questions. Did participants think about their intended duration more often, and what changed in the session records?

**78% (18/23)** of participants kept a higher share of their promises in the second half of the pilot. Across **224 sessions**, the overall share was **44% (49/111)** in the first half and **65% (74/113)** in the second. In the follow-up survey, **19/23** participants said they thought more often about how long they intended to stay before opening an app.

## Surveys and pilot study

| Study | Original link | Repository copy |
|---|---|---|
| Baseline questionnaire | [Open](https://docs.google.com/forms/d/e/1FAIpQLSel2z5YIk5fF_rKRq5LePadvMqPJzDcUDbEGP2_b9o4TYWd3g/viewform?usp=preview) | [View](Anketler/Surveys/Baslangic_Anketi%20-%20Baseline_Questionnaire.docx) |
| Baseline survey results | [Open](https://docs.google.com/document/d/1c-pI-uJ6aUQu9s4eTaGXgfD01w2hi-6ztQlrqvw-Qe4/edit?usp=sharing) | [View](Anketler/Surveys/Baslangic_Anketi_Sonuclari%20-%20Baseline_Results.pdf) |
| Follow-up questionnaire | [Open](https://docs.google.com/forms/d/e/1FAIpQLSe-q57Af6lTBEtNHSstWPucwQkhsNQHOCqNwf4JZMFszdAiyA/viewform?usp=preview) | [View](Anketler/Surveys/Degerlendirme_Anketi%20-%20Followup_Questionnaire.docx) |
| Follow-up survey results | [Open](https://docs.google.com/document/d/1ZYAXJNFvL9lLWHWLl9GaFuUiCgEiXFP9CbJnTXZia10/edit?usp=sharing) | [View](Anketler/Surveys/Degerlendirme_Anketi_Sonuclari%20-%20Followup_Results.pdf) |
| Pilot session records | [Open](https://docs.google.com/document/d/15G8Apsv2lWXuIXK7XvPPJScjErKR5XExHUhKRjpgAT8/edit?usp=sharing) | [View](Anketler/Surveys/Pilot_Oturum_Kayitlari%20-%20Pilot_Session_Records.pdf) |

## Privacy and demo scope

Time prediction, local session history, and CSV evaluation run in the browser. Live Coach access is optional and sends the relevant request to the selected provider when enabled. The web demo simulates sessions and uses sample friend profiles.

## Repository and coursework

The folders contain copies of the research materials, deployed demo, and current presentation. Dated coursework remains in its original locations.

| Deliverable | File |
|---|---|
| Literature, data and technology review | [Turkish PDF](Literat%C3%BCrTaramas%C4%B1S%C3%96Z%C3%9CMS%C3%96Z_Grup5.pdf) · [English PDF](LiteratureReview_MyWordIsMyBond_Group5.pdf) |
| Concept note and implementation plan | [Word](Group5_ConceptNoteandImplementationSubmission.docx) |
| Data preparation and model exploration | [Word](SozumSoz_Data_Preparation_and_Model_Exploration.docx) |
| Model refinement and testing | [PDF](Model%20Refinement_SozumSoz_Group5.pdf) |
| Deployment | [PDF](Deployment%20Submission.pdf) |
| Hackathon ML archive | [ZIP](sozumsoz_ml.zip) |

We withdrew the hackathon ROC-AUC figures of 0.881 and 0.784 because we could not reproduce them. The chronological test above evaluates the deployed model. [LSApp study](https://doi.org/10.1145/3447678)
