# IPL Crunch '26: Advanced Contextual Analytics Console

An enterprise-grade sports intelligence application engineering deep contextual metrics across historical seasons of the Indian Premier League (2021–2025). This platform bypasses traditional raw aggregate statistics to expose true situational value—mapping how toss decisions tilt match outcomes, where winning teams separate run-scoring pace across specific match phases, and individual bowler tactical efficiency under high-leverage pressure.

---

## 📂 Repository Structure

* **`ipl_matches.csv`**: The primary data asset containing raw transactional ball-by-ball delivery log entries across multiple IPL competitive seasons.
* **`ipl_analysis.ipynb`**: The data engineering and pre-processing pipeline script written in Python. Handles raw data ETL, feature engineering, structural map-reductions for match phases, and advanced index calculations.
* **`ipl_analysis.twbx`**: The finalized, packaged Tableau BI Dashboard file containing the dark-themed interactive visual user interface layout.

---

## 🛠️ Data Engineering & ETL Pipeline (`ipl_analysis.ipynb`)

Before visualization, the raw transactional rows were passed through a comprehensive Python pre-processing workflow using `pandas` and `numpy`:
* **Match Phase Segmentation:** Individual overs were categorized into distinct chronological chapters: *Powerplay (Overs 0–5), Middle Overs (Overs 6–14), and Death Overs (Overs 15–19)*.
* **Tactical Wicket Filtering:** Created a boolean flag to isolate true bowler-controlled dismissals, programmatically omitting non-bowler interventions like run-outs and retired hurts.
* **Bowler Archetype Mapping:** Implemented a structural dictionary to classify top bowler names into explicit tactical styles (*Mystery Spin, Wrist Spin, Finger Spin, Express Pace, Swing Specialists, and Cutters*).

---

## 🎯 Key Analytical Findings

1. **The Toss Neutrality:** Macro analysis disproves common assumptions by establishing a near-perfect statistical equilibrium—toss winners secure match victories in exactly 50.5% of fixtures, compared to 49.5% for toss losers.
2. **Phase Scoring Deltas:** Gaps between winning and losing teams widen heavily across the timeline, peaking in the Middle Overs where winning teams maintain a dominant +7.8 run average margin over losing squads.
3. **True Strike Rate Supremacy:** Introduces a contextual metric tracking runs scored above or below par per 100 balls against an over-by-over historical baseline, highlighting Phil Salt (+41.8) and Travis Head (+41.4) as the competition's most explosive assets.
4. **Clutch Containment:** Isolates high-pressure performance logs (Overs 10–19), identifying Sunil Narine as the premier defensive asset with an elite 6.61 economy rate and a boundary concession rate restricted below 9.8%.

---

## 🖥️ Interactive Dashboard Architecture (`ipl_analysis.twbx`)

The engineered feature vectors were compiled into a unified 2x2 interactive grid command console within Tableau Public, styled with a premium dark theme inspired by the Chennai Super Kings (CSK) franchise identity:
* **Toss Metrics Module:** A dual-axis donut chart tracking toss-to-match conversion trends with a seamless dark-filled core cutout.
* **Innings Phase Separation:** Driven by complex Fixed Level of Detail (LOD) expressions to aggregate phase scoring volumes without duplication errors.
* **Batter Intent Matrix:** An expansive scatter plot mapping Boundary Execution Percentage against Dot Ball Retention Percentage to separate explosive strikers from traditional anchors.
* **Real-Time Cross-Filtering:** Global interactive filter actions are mapped across all elements; clicking any visual segment dynamically updates the entire layout context across the canvas.

---
