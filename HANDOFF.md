# FetalGuard AI: handoff for a new Claude chat

Written 30 December 2026 from the project's chats, both GitHub repositories, the results files and the paper.
Check anything that may have changed since then before relying on it.

## Claude: start here

You are continuing a finished-but-not-submitted university project. Do this first:

1. Read this whole file. Do not rebuild the project or retrain models; the work below is done.
2. Get the code from **FetalGuard-AI-v2** (link in section 2). If you cannot reach GitHub, ask for the repository ZIP
   (GitHub page > Code > Download ZIP).
3. Check today's date against the deadlines in section 1, then ask the user which of the "What to do next" items
   (section 3) to start. If they just say "next" or "continue", start with the first item that is not done.
4. Follow the working rules in section 7.

## 1. The project

- **What it is:** machine learning on cardiotocography (CTG: fetal heart rate and contractions), with a web demo.
  A research prototype, not a medical device.
- **Course:** AI372 Machine Learning, University of Management and Technology, Lahore.
- **Instructor:** Noreen Ashraf. Older notes name Sir Tariq Mahmood; the user corrected this.
- **Group:** Muhammad Abdullah (F2024376336), Tuba Aftab (F2024376317), Mohtashim Shahid (F2024376504).

| Phase | Due | Marks | State |
|---|---|---|---|
| 1. Proposal and literature review | 18 Dec 2026 | 20 | Finished. The chats do not say whether it was submitted |
| 2. Implementation and results | 8 Jan 2027 | 45 | Material ready, not yet submitted as far as the chats show |
| 3. Paper, slides, demo, viva | 18 Jan 2027 | 35 | Drafted: paper, 6 slides, viva notes. Contributions are blank |

Course rules that matter: compare 3-4 algorithms on the same test data, avoid leakage, paper of 8-10 pages in IEEE
format, 5-6 slides, every member takes part in the viva, a contribution statement, AI help must be disclosed, no
invented results. A well-explained negative result is accepted.

## 2. Where everything is

- **Main repository (use this one):** https://github.com/thecipher-dev/FetalGuard-AI-v2, branch `main`
- **Old repository (v1 app):** https://github.com/thecipher-dev/FetalGuard-AI
- **Live demo:** https://thecipher-dev.github.io/FetalGuard-AI-v2/ ("Read a trace" page: add `#/read`)

The GitHub account used to be called `abdu11ah11-code`. Both repositories now sit under `thecipher-dev`, with the same
account number. Old repository links redirect, but **the old demo link no longer opens** (checked 30 December).

| In FetalGuard-AI-v2 | What it holds |
|---|---|
| `docs/v2/paper/final/` | IEEE paper, 8 pages (Word and PDF). `build_paper.js` rebuilds it |
| `docs/v2/slides/` | 6 viva slides (PDF, and HTML source) |
| `docs/v2/viva_notes.md` | Likely questions with answers, demo order, contribution table |
| `docs/v2/paper/03_*.md`, `04*.md` | Draft Dataset, Methodology and Results sections for Phase 2 |
| `reports/v2/phase2/final_results.md` | Main results table; graphs are in the same folder |
| `reports/v2/phase3/` | Stricter evaluation and the Caesarean shortcut study |
| `docs/v2/PLAN.md` | Scope, status, known weaknesses |
| `fetalguard/`, `scripts/v2/`, `tests/` | v2 research code. Run commands are in `README.md` |
| `web/` | The live v2 demo, deployed from `main` by GitHub Actions |
| `ml/`, `backend/`, `frontend/`, `models/` | The v1 app: FastAPI and a React dashboard, run locally |

The final Phase 1 proposal (10 pages, built around JNU-CTG) is not in this repository. It is in the old repository's
open [PR 6](https://github.com/thecipher-dev/FetalGuard-AI/pull/6) as `docs/FetalGuard_AI_Phase1_Proposal.docx` and `.pdf`.

Not in git: raw datasets (`scripts/v2/download_data.py` fetches them) and trained v2 networks. JNU-CTG is also on the
user's Windows PC, in the project folder under `data/external/jnu_ctg/`. That PC has an RTX 4050 GPU.

## 3. What to do next

**Needed before submitting**

1. **Fix the dead demo link.** The old address is in the paper (`build_paper.js`, Word, PDF), the slides, the viva notes,
   `README.md` and `web/README.md`. Replace it with the new one and rebuild the Word, PDF and slide files. If the
   user plans to rename the GitHub account back, ask first, because that would change the address again.
2. **Fill in the contribution table** in `docs/v2/viva_notes.md`. Each member must say what they did. Never invent this.
3. **Prepare the Phase 2 submission (8 January):** code with run instructions, draft Dataset and Methodology sections,
   the results table with graphs, and which algorithm won, why, and the problems faced. It all exists; it needs checking
   and packing in the form the instructor wants. Use the corrected numbers in section 4.
4. **All three members read the paper and practise the viva** with the notes and the live demo.

**Worth preparing for: the proposal and the paper differ**

- The proposal promised SVM, Random Forest, XGBoost and an MLP on JNU-CTG. The final comparison has no MLP; it uses
  logistic regression and LightGBM as well. The viva notes have an answer for this.
- It promised SHAP explanations. The v1 app and the demo's UCI model have them, but the paper reports none.
- It asked how our 21 features compare with the dataset's own 108. We measured how well the values agree, but the paper
  has no model comparison between the two sets.

**Optional**

- Copy v1 app fixes made in the old repository on 18-29 December into v2 (its PRs 7-14). v2 still has the older code.
  They cover CSV record IDs, infinite values in CSVs, `%` and `_` in history search, end-of-day date filters and a SHAP
  cache bug, plus many tests. This matters only if the v1 dashboard is shown.
- Merge or close the old repository's PR 6.
- Repeat the SimCLR pre-training and test it on the corrected window. This needs JNU-CTG and about 15 minutes of GPU.
- Not built from the original plan: server with accounts and database, MC dropout, SHAP for v2 models, testing on another
  hospital's data. The paper lists the scientific limits.

## 4. Results to quote

| Dataset | Question | Best result |
|---|---|---|
| UCI, 2,126 segments of 352 exams | Expert class: Normal, Suspect, Pathological | **LightGBM**: accuracy 93.9%, balanced accuracy 0.939, macro-F1 0.910, 32 of 35 Pathological found |
| JNU-CTG, 20,769 recordings, 12,606 pregnancies | Expert reading: Normal or Abnormal | **1D CNN** on raw signals: AUC 0.898, accuracy 81.3% (best feature model 0.870). Averaging three networks gives 0.901, a negligible gain |
| CTU-UHB, 552 births, 40 acidaemic | Cord blood pH below 7.05 (a real outcome) | About **0.7** AUC after the shortcut is removed (0.68-0.73) |

**Do not present these as final results:**

- **96.5% accuracy and 35 of 35 (v1):** rows from the same exam were in both training and test data. Keep v1 and v2
  scores separate.
- **0.829 AUC on CTU-UHB:** the models were chosen using births that were then scored. Chosen fairly it is **0.799**, not
  clearly better than XGBoost (p = 0.18).
- **0.951 or other CTU-UHB test-only scores:** that test set has only 8 acidaemic babies.

**The main finding, and the "improvement" in the paper:** in Caesarean births the monitor comes off a median of 17.9 minutes
before the file ends (19 seconds in vaginal births), and Caesareans hold 15 of the 40 acidaemic babies. Models were partly
recognising Caesareans from the empty ending. The input window now ends when monitoring stopped
(`fetalguard/shortcut.py`). The score fell, but it is more honest.

Other findings: class weights beat SMOTE on UCI. JNU expert labels do not track asphyxia (0.74% against 0.75%). Our event
detector beat three of four published methods on FHRMA but marks too many decelerations (1,378 against 907).

## 5. How it got here

1. **14-15 Dec:** chose fetal health from a list of ideas. Built v1: four models, SHAP, FastAPI, React dashboard, landing page.
2. **15-17 Dec:** wrote the literature review, then a formal proposal, rewritten around JNU-CTG at the user's request.
3. **16 Dec:** the user asked for a research-grade v2. Phase 1 added three datasets and found the v1 leakage.
4. **17-18 Dec:** six modelling steps: classical models, imbalance, deep networks, pre-training, detector check, ensembles.
   Then a pass on weak spots: 552-birth scoring, significance tests, calibration, CI.
5. **18 Dec:** built and deployed the v2 web demo, using the design and 3D landing page that Codex made for `frontend/`.
6. **22-23 Dec:** stricter evaluation, the shortcut finding, trace reader page, paper, slides and viva notes. Merged as PR 4.
7. **22-29 Dec:** separate v1 fixes and tests in the old repository only.

## 6. Decisions already made

- Targets: UCI 3 classes; JNU Normal or Abnormal; CTU-UHB pH below 7.05.
- Splits keep each exam, pregnancy or birth on one side. Seed 42; splits are saved in `data/splits/`.
- Class weights for imbalance; alarm thresholds chosen on development data, never on the test set.
- LightGBM is the final UCI model. The stricter deceleration rule stays off, because it did not help.
- Five UCI features that cannot be rebuilt from raw signals are left out of cross-dataset models.
- The Oxford CTG archive is private. An access email was drafted; the chats show no sign that it was sent.

## 7. Working rules

- **Push every change to FetalGuard-AI-v2**, even one line. This is the user's standing rule.
- Explain things in short, simple words, and give one step at a time. The user asked for this.
- Real numbers only, each from a script in the repository. State limits openly.
- Other people and tools also push to these repositories. Pull first, and never force-push.
- Keep the "Research demo, not for clinical use" notice.

## 8. State when this was written

- FetalGuard-AI-v2 `main` was at commit `21e1841` (23 December). Its CI and site deployment passed, and it had no open PRs.
- Tests re-run on 30 December: 81 passed, 3 skipped (they need PyTorch or downloaded datasets).
- The live demo opened at the new address. The models were not retrained for this summary.
