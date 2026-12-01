**[TÜRKÇE OKUMAK İÇİN TIKLAYIN](README.md)**

<img src="Gorseller/Visuals/sozumsoz-logo.svg" width="88" alt="SözümSöz app icon">

# SözümSöz (My Word Is My Bond)

**Before opening an app, choose how long you want to stay. When you finish, see whether you kept your promise.**

Samsung Innovation Campus AI · Cohort 18 · Capstone Group 5

Çağan Erdem Üstündağ and Begüm Somay · Instructor Eda Nur Saruhan

[**Open the live demo**](https://sozum-soz-demo.roanseahorse32.chatgpt.site/) · [Final presentation](Sunum/Presentation/S%C3%B6z%C3%BCmS%C3%B6z_Sunum.pdf) · [Download HTML](https://raw.githubusercontent.com/edasaruhan/SIC_AI_18_Capstone_Group_5/main/Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.html) · [QR code](Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png)

<a href="https://sozum-soz-demo.roanseahorse32.chatgpt.site/"><img src="Demo/Live%20Demo/S%C3%B6z%C3%BCmS%C3%B6z.png" width="112" alt="Live demo QR code"></a>

## Surveys and pilot study

| Study | Original link | Repository copy |
|---|---|---|
| Baseline questionnaire | [Open](https://docs.google.com/forms/d/e/1FAIpQLSel2z5YIk5fF_rKRq5LePadvMqPJzDcUDbEGP2_b9o4TYWd3g/viewform?usp=preview) | [View](Anketler/Surveys/Baslangic_Anketi%20-%20Baseline_Questionnaire.docx) |
| Baseline survey results | [Open](https://docs.google.com/document/d/1c-pI-uJ6aUQu9s4eTaGXgfD01w2hi-6ztQlrqvw-Qe4/edit?usp=sharing) | [View](Anketler/Surveys/Baslangic_Anketi_Sonuclari%20-%20Baseline_Results.pdf) |
| Follow-up questionnaire | [Open](https://docs.google.com/forms/d/e/1FAIpQLSe-q57Af6lTBEtNHSstWPucwQkhsNQHOCqNwf4JZMFszdAiyA/viewform?usp=preview) | [View](Anketler/Surveys/Degerlendirme_Anketi%20-%20Followup_Questionnaire.docx) |
| Follow-up survey results | [Open](https://docs.google.com/document/d/1ZYAXJNFvL9lLWHWLl9GaFuUiCgEiXFP9CbJnTXZia10/edit?usp=sharing) | [View](Anketler/Surveys/Degerlendirme_Anketi_Sonuclari%20-%20Followup_Results.pdf) |
| Pilot session records | [Open](https://docs.google.com/document/d/15G8Apsv2lWXuIXK7XvPPJScjErKR5XExHUhKRjpgAT8/edit?usp=sharing) | [View](Anketler/Surveys/Pilot_Oturum_Kayitlari%20-%20Pilot_Session_Records.pdf) |

## What is SözümSöz?

We built SözümSöz to help people who spend longer than planned on their phones act on their own time decisions. When opening an app, you set a time promise. You see the probability of keeping it, receive a reminder when appropriate, and review the outcome afterward. The choice to continue stays with you.

## How do you use it?

1. Open the live demo or open the HTML file in your browser.
2. Pick an app such as Instagram and choose how long you want to stay.
3. Review the Hook Score and time prediction, then start your promise.
4. End the session and review the outcome and your progress in Profile.

Open the tutorial on your first visit. The web demo simulates app sessions within the prototype.

![Decision flow](Gorseller/Visuals/decision-flow.png)

## SözümSöz features

| Feature | What it does |
|---|---|
| **Time promise and reminder** | Choose a duration, see your estimate, and reconsider your choice when an appropriate reminder appears. |
| **Hook Score** | An app score for attention-retaining design features such as infinite scroll. |
| **Kintsugi tree, badges and friends** | See progress in your tree and badges. The Friends screen illustrates peer support with sample profiles. |
| **Break Bank** | Choose a short break with breathing, movement, or nature sounds. |
| **Coach and statistics** | Use suggested questions, history-based guidance, tasks, and summaries. |
| **Evidence panel** | Recalculate ROC-AUC, Brier, and ECE in your browser using 24 simulated sample records. |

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

In our pilot, we recorded **224 sessions with 23 participants**. When we split each participant’s sessions into two halves, promise keeping was **49/111 (44%)** in the first half and **74/113 (65%)** in the second. It increased for **18/23 participants**. In the follow-up survey, **19/23 participants** said they thought more often about how long they would stay before opening an app. The pilot had no comparison group.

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
