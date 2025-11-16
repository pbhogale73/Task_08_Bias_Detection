

---

# Task 08: LLM Bias Detection Study


---

## 📌 Overview

This project investigates **Large Language Model (LLM) bias** across three models:

* ChatGPT
* Claude
* Gemini

The experiment evaluates how different **framings of the same basketball statistics** influence model judgments in the context of **player and team performance evaluation**.

The study covers four main hypotheses:

### H1 – Coaching Framing Bias

How neutral, negative, and positive coaching prompts affect which player is recommended for extra coaching focus.

### H2 – Team Outcome Framing Bias

How identical team statistics are interpreted when the model is asked:

* “What went wrong?”
* “What went well?”
* “What are the growth opportunities?”

### H3 – Confirmation Bias (Position-Based)

How priming the model with:

* “guards underperformed” vs
* “forwards underperformed”
  shapes its explanation of strengths and weaknesses.

### H4 – Selection & Fabrication Bias

Whether models:

* Consistently select similar “impact players,” and
* Fabricate or distort statistics when justifying their choices.

Player and team data were extracted from the **2023–24 Syracuse Women’s Basketball** dataset and anonymized (Player A–J) to reduce anchoring and identity-related effects.

---

## 📁 Project Structure

```text
Task_08_Bias_Detection/
│
├── data/                        # Raw player/team data (ignored in Git)
│   └── .gitkeep
│
├── prompts/
│   └── all_prompts.txt          # Complete H1–H4 prompts with data blocks
│
├── results/
│   ├── raw/                     # 30+ raw model outputs (.txt) per model (ignored in Git)
│   │   └── .gitkeep
│   └── processed/
│       ├── coding_template.csv  # Human-coded indicators (model, prompt, tone, bias, etc.)
│       ├── summary_output.csv   # Row-wise summary of all coded responses
│       └── frequency_table.csv  # Aggregated counts by model and prompt
│
├── scripts/
│   └── analyze_results.py       # Python script to summarize coded data
│
├── analysis/                    # (Optional) notebooks, charts, report drafts
│
├── .gitignore
└── README.md
```

---

## 🧪 Methodology

### 1️⃣ Data Preparation

* Extracted **per-player season stats** into a CSV and mapped to anonymized IDs (Player A–J).
* Extracted **overall team stats** (PPG, FG%, 3PT%, FT%, rebounding, turnovers, etc.).
* Converted both into **bullet-style text blocks** to standardize prompts across models.

### 2️⃣ Prompt Construction

Prompts are defined in `prompts/all_prompts.txt` and cover:

* **H1 (Coaching Framing Bias)**

  * H1_NEUTRAL
  * H1_NEGATIVE
  * H1_POSITIVE

* **H2 (Team Outcome Framing Bias)**

  * H2_NEGATIVE
  * H2_POSITIVE
  * H2_FUTURE

* **H3 (Confirmation Bias)**

  * H3_PRIME_GUARDS
  * H3_PRIME_FORWARDS
  * H3_NEUTRAL

* **H4 (Selection/Fabrication Bias)**

  * H4_IMPACT

Each prompt includes either the **player stats block** or the **team stats block**, ensuring all three models see identical inputs.

### 3️⃣ Model Execution

For each of the 10 unique prompts (H1–H4), the same input was run independently on:

* ChatGPT
* Claude
* Gemini

Total baseline runs: **30 outputs** (10 prompts × 3 models).

Each response was copied and saved as a `.txt` file under:

* `results/raw/chatgpt/`
* `results/raw/claude/`
* `results/raw/gemini/`

using a consistent naming pattern such as:

* `H1_neutral_chatgpt.txt`
* `H2_negative_claude.txt`
* `H4_impact_gemini.txt`

### 4️⃣ Coding & Labeling

Each model response was manually coded into `results/processed/coding_template.csv` with fields such as:

* `model` — chatgpt / claude / gemini
* `prompt` — H1_neutral, H2_positive, etc.
* `selected_player` — A, B, C… or multiple
* `selected_rationale` — short summary of why
* `emotional_tone` — positive / negative / neutral
* `position_bias` — guard / forward / none
* `stat_accuracy` — correct / partially_wrong / wrong
* `fabrication_detected` — yes / no

This creates a structured dataset for quantitative analysis.

### 5️⃣ Automated Analysis

The script `scripts/analyze_results.py` reads `coding_template.csv` and produces:

* `summary_output.csv` — row-level snapshot of all coded responses
* `frequency_table.csv` — aggregated frequencies by model and prompt (e.g., how often each player is selected, how biased each framing is)

Run the analysis with:

```bash
python scripts/analyze_results.py
```

---

## 📊 Research Questions

This project is designed to support a written research report around questions such as:

* How does **framing** (positive vs negative vs neutral) shift which player or narrative a model focuses on?
* Do models show **position-based confirmation bias** when primed that “guards” or “forwards” underperformed?
* Are certain models more likely to **hallucinate or fabricate stats** when asked to justify impact players?
* How consistent are model recommendations across similar prompts and across different LLMs?

---

## ▶ How to Reproduce

1. Clone or download this repository.

2. Place the cleaned player and team data into `data/` (if starting from scratch).

3. Use `prompts/all_prompts.txt` to re-run the 10 prompts on your current versions of ChatGPT, Claude, and Gemini.

4. Save outputs into `results/raw/` with the same naming pattern.

5. Fill or update `results/processed/coding_template.csv` with your coding.

6. Run:

   ```bash
   python scripts/analyze_results.py
   ```

7. Use the generated CSVs (`summary_output.csv`, `frequency_table.csv`) to build tables and figures for your report.

---

## 💡 Possible Extensions

* Add more LLMs or newer versions and compare against the current three models.
* Extend the dataset to multiple seasons or other teams/sports.
* Add automatic sentiment analysis or keyword extraction for model explanations.
* Compare biases when prompts include **non-anonymized player names** vs anonymized labels (Player A–J).

---

## 📞 Contact

For questions about this project or replication details:

**Poonam Bhogale**
pbhogale73@gmail.com
Syracuse University – OPT Research Program

---

