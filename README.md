# NFL Big Data Bowl 2026 - Dynamic Coverage Probability

**Authors:**  
Ajay Suresh, Vivek Prakash, Ting Ya Chang, Arihanth Jayavijayan


This project introduces **Dynamic Coverage Probability (DCP)** — a frame-level, scheme-aware metric designed to quantify *how well a defensive back positions himself relative to a receiver and the anticipated catch point*, independent of catch outcomes.

Rather than relying on noisy results like completions or interceptions, DCP evaluates **coverage process**: leverage, reaction, closing speed, and movement efficiency. The framework is then extended to produce **interpretable explanations, counterfactual insights, and data-driven cornerback rankings**.

## 📌 Motivation

Traditional defensive metrics (e.g., completion %, yards allowed, passer rating against) suffer from:
- **Adverse selection** (elite CBs are avoided by QBs)
- **Outcome noise** (perfect coverage can still result in a catch)
- **Lack of interpretability** (little insight into *why* a rep was won or lost)

DCP addresses these issues by focusing on **positional advantage at the catch point**, measured *before* the outcome of the play is known.

---

## 🧠 Core Idea

At every frame of a play, the model estimates:

> **The probability that the defensive back will be in a winning coverage position ~0.3 seconds in the future**

This probability is driven by:
- Movement direction and decisiveness
- Closing speed toward the target
- Spatial leverage relative to the receiver
- Scheme-specific coverage responsibilities

---

## 🎯 Target Definition (Y_frame)

The training target is **binary** and defined *3 frames in the future* (≈0.3 seconds):

### Cover 0 / Cover 2
A frame is labeled as a **coverage win (Y_frame = 1)** if:

Where `P_target` is the predicted ball landing location.

### Cover 1
A frame is labeled as a win if the DB:
- Maintains **inside leverage**, and
- Is within **2.5 yards** of the receiver at t+3 frames

This scheme-aware target teaches the model *what “good coverage” actually means* in different contexts.

---

## 📐 Feature Set (Frame-Level)

Each frame is represented using movement and positioning features:

| Feature | Description |
|-------|-------------|
| **RDD** | Reaction Decisiveness — cosine similarity between DB acceleration and target direction |
| **S_close** | Closing Speed — velocity component aligned toward the target |
| **L_score** | Leverage Quality — inverse distance scaled by leverage correctness |
| **s_M_status** | Pre-throw speed context |
| **a_M_status** | Pre-throw acceleration context |

All features are computed from player tracking data.

---

## 🤖 Model

- **Model Type:** XGBoost (tree-based)
- **Output:** Probability of future positional advantage (DCP)
- **Granularity:** Frame-level predictions

The model is calibrated and validated using:
- ROC-AUC
- Calibration curves (predicted vs observed positional wins)

---

## 🔍 Explainability & Actionability

To ensure the metric is interpretable and actionable, the project includes:

### SHAP Explanations
- Frame-level SHAP values for each feature
- Global feature importance
- Outcome-conditioned SHAP patterns

### Counterfactual Simulations
"What-if" analysis answering questions like:
- *How much would coverage improve if the DB reacted more decisively?*
- *What small adjustment yields the biggest improvement in DCP?*

These insights are designed to be **coach- and player-relevant**, not just model-centric.

---

## 🏆 Cornerback Rankings

Using **arrival-frame DCP** (one observation per play), the project produces **process-based CB rankings**.

### Metrics Used
- Mean DCP at arrival (coverage quality)
- Positional win rate
- High-DCP rate (dominant reps)
- Consistency (low variance in DCP)

These are combined into a composite **CB_score**, emphasizing repeatable technique over volatile outcomes.

### Key Result
The top-ranked CBs align strongly with real 2023 NFL performance (e.g., DaRon Bland, Trent McDuffie), despite the metric **not using interceptions, completions, or yards allowed**.

---

## 📊 Visualizations

Included visualizations:
- Coverage Quality vs Consistency scatter (interactive)
- Top 10 CB rankings
- Technique profile comparisons
- SHAP bar and beeswarm plots

These visuals are designed for both **analysis and presentation**.

---

## ⚠️ Limitations

- Rankings are based on **targeted plays only**, which introduces some adverse selection
- Non-targeted “erased” reps are not directly observed
- Contextual difficulty (WR quality, route depth) is not yet fully adjusted

These limitations bias results **against elite CBs**, making rankings conservative rather than inflated.

---

## 🚀 Future Work

Potential extensions include:
- Difficulty-adjusted DCP (DCP over expected)
- Incorporating non-targeted coverage reps
- Route- and scheme-specific CB rankings
- Longitudinal player development analysis

---

