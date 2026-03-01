# Homework Assignment 1: Multi-criteria decision making / Social Choice

**Author:** Raimova Alina

## 1. Problem Description

Recently, I was thinking about studying abroad. Choosing the right city for a study-abroad semester is a complex real-life decision that affects a student's academic performance, personal growth, and financial well-being. With dozens of European universities offering exchange programmes, narrowing down the options requires simultaneously weighing multiple — often conflicting — criteria: a city might have top-ranked universities but prohibitively high living costs, or be very safe but lack cultural vibrancy.

So, for this purpose I chose 12 cities in Europe as alternatives and evaluate them across.
Cities: Berlin, Amsterdam, Barcelona, Vienna, Prague, Lisbon, Copenhagen, Milan, Helsinki, Dublin, Zurich, Warsaw.

The data are drawn from publicly available indices and rankings for 2024–2025:

- **Cost of Living (CoL)** — Numbeo Cost of Living Index; a relative consumer-price indicator (higher = more expensive). *Minimise.*
- **Safety Index** — Numbeo Safety Index on a 0–100 scale (higher = safer). *Maximise.*
- **QS World University Ranking (QS)** — best-ranked university position in the city (lower position = better). *Minimise.*
- **English Proficiency Index (EPI)** — EF country-level English-language skill score (higher = better). *Maximise.*
- **Average Annual Tuition (€)** — typical tuition fee for international students (lower = cheaper). *Minimise.*
- **Cultural Attractions Score** — expert composite rating on a 1–10 scale (higher = richer). *Maximise.*
- **Distance to City Centre (km)** — typical campus-to-centre distance (lower = more convenient). *Minimise.*
- **Student-Friendliness Score (StdFr)** — composite index from QS Best Student Cities, rescaled to 0–100 (higher = friendlier). *Maximise.*

The most important criteria are: Cost of Living (CoL), QS World University Ranking (QS), Average Annual Tuition (€)

This problem is important because an informed choice saves money, maximises academic value, and improves quality of life during the exchange period.

### 1.1 Raw Data

The table below presents the original (un-transformed) data for the 12 cities across 8 criteria. Criteria marked (min) are those where a lower value is preferable; all others are marked (max).

| City | CoL (min) | Safety (max) | QS (min) | EPI (max) | EduCost (min) | Culture (max) | Dist (min) | StdFr (max) |
|-------------|-----------|--------------|----------|-----------|---------------|---------------|------------|-------------|
| Berlin | 65.3 | 43.2 | 87 | 616 | 600 | 8.5 | 1.2 | 86 |
| Amsterdam | 73.5 | 52.8 | 53 | 663 | 2300 | 8.7 | 0.8 | 82 |
| Barcelona | 61.8 | 49.5 | 149 | 545 | 2000 | 9.3 | 3.5 | 78 |
| Vienna | 68.2 | 73.6 | 130 | 616 | 750 | 9.0 | 1.0 | 84 |
| Prague | 48.7 | 72.1 | 246 | 573 | 500 | 8.8 | 0.5 | 75 |
| Lisbon | 69.4 | 62.3 | 221 | 596 | 1100 | 8.2 | 5.2 | 72 |
| Copenhagen | 83.6 | 69.7 | 76 | 636 | 750 | 7.8 | 1.5 | 70 |
| Milan | 72.1 | 50.3 | 111 | 535 | 1800 | 9.1 | 4.0 | 77 |
| Helsinki | 73.8 | 72.8 | 107 | 618 | 300 | 7.0 | 0.7 | 68 |
| Dublin | 78.2 | 47.6 | 81 | 700 | 3000 | 7.5 | 0.3 | 73 |
| Zurich | 131.6 | 78.4 | 7 | 563 | 1460 | 7.3 | 0.9 | 80 |
| Warsaw | 43.5 | 68.9 | 262 | 598 | 400 | 7.2 | 0.6 | 65 |

### 1.2 Converting minimisation criteria to maximisation

Four criteria require minimisation: Cost of Living, QS Ranking, Education Cost, and Distance to Centre. We convert them using the transformation

$$
x'_{ij} = \max_k\{x_{kj}\} - x_{ij}
$$

so that a higher converted value is always preferable.

- **Cost of Living**: max = 131.6, so $x'_{ij} = 131.6 - x_{ij}$.
- **QS Ranking**: max = 262, so $x'_{ij} = 262 - x_{ij}$.
- **Education Cost**: max = 3000, so $x'_{ij} = 3000 - x_{ij}$.
- **Distance to Centre**: max = 5.2, so $x'_{ij} = 5.2 - x_{ij}$.

Data after converting minimisation criteria to maximisation:

| City | CoL | Safety | QS | EPI | EduCost | Culture | Dist | StdFr |
|-------------|-------|--------|-------|-------|---------|---------|------|-------|
| Berlin | 66.3 | 43.2 | 175.0 | 616.0 | 2400.0 | 8.5 | 4.0 | 86.0 |
| Amsterdam | 58.1 | 52.8 | 209.0 | 663.0 | 700.0 | 8.7 | 4.4 | 82.0 |
| Barcelona | 69.8 | 49.5 | 113.0 | 545.0 | 1000.0 | 9.3 | 1.7 | 78.0 |
| Vienna | 63.4 | 73.6 | 132.0 | 616.0 | 2250.0 | 9.0 | 4.2 | 84.0 |
| Prague | 82.9 | 72.1 | 16.0 | 573.0 | 2500.0 | 8.8 | 4.7 | 75.0 |
| Lisbon | 62.2 | 62.3 | 41.0 | 596.0 | 1900.0 | 8.2 | 0.0 | 72.0 |
| Copenhagen | 48.0 | 69.7 | 186.0 | 636.0 | 2250.0 | 7.8 | 3.7 | 70.0 |
| Milan | 59.5 | 50.3 | 151.0 | 535.0 | 1200.0 | 9.1 | 1.2 | 77.0 |
| Helsinki | 57.8 | 72.8 | 155.0 | 618.0 | 2700.0 | 7.0 | 4.5 | 68.0 |
| Dublin | 53.4 | 47.6 | 181.0 | 700.0 | 0.0 | 7.5 | 4.9 | 73.0 |
| Zurich | 0.0 | 78.4 | 255.0 | 563.0 | 1540.0 | 7.3 | 4.3 | 80.0 |
| Warsaw | 88.1 | 68.9 | 0.0 | 598.0 | 2600.0 | 7.2 | 4.6 | 65.0 |

### 1.3 Criteria importance

The weights reflect the relative importance of each criterion for a prospective exchange student. Cost of Living and Education Cost receive the highest weights because budget constraints are the primary concern for most students. QS Ranking is also highly important, while Distance to Centre and Student-Friendliness are given the lowest weight as a minor convenience factor.

| Criterion | Weight | Rationale |
|----------------------|--------|------------------------------------------|
| Cost of Living | 0.25 | Primary budget constraint |
| Safety Index | 0.10 | Important but secondary |
| QS Ranking | 0.15 | Academic quality matters significantly |
| English Proficiency | 0.10 | Language-barrier consideration |
| Education Cost | 0.20 | Direct financial impact on tuition |
| Cultural Attractions | 0.10 | Enrichment of the exchange experience |
| Distance to Centre | 0.05 | Minor convenience factor |
| Student-Friendliness | 0.05 | Overall student quality-of-life |
| **Total** | **1.00** | |

## 2. Normalization

I've decided to normalize data in [0, 10] scale. After conversion, each criterion is normalised to [0, 10] via min–max scaling:

$$\bar{x}_{ij} = \frac{x'_{ij} - \min_k\{x'_{kj}\}}{\max_k\{x'_{kj}\} - \min_k\{x'_{kj}\}} \times 10$$

The resulting normalised decision matrix (all criteria maximised):

| City | CoL | Safety | QS | EPI | EduCost | Culture | Dist | StdFr |
|-------------|------|--------|------|--------|---------|---------|------|-------|
| Berlin | 7.53 | 0.00 | 6.86 | 4.91 | 8.89 | 6.52 | 8.16 | 10.00 |
| Amsterdam | 6.59 | 2.73 | 8.20 | 7.76 | 2.59 | 7.39 | 8.98 | 8.10 |
| Barcelona | 7.92 | 1.79 | 4.43 | 0.61 | 3.70 | 10.00 | 3.47 | 6.19 |
| Vienna | 7.20 | 8.64 | 5.18 | 4.91 | 8.33 | 8.70 | 8.57 | 9.05 |
| Prague | 9.41 | 8.21 | 0.63 | 2.30 | 9.26 | 7.83 | 9.59 | 4.76 |
| Lisbon | 7.06 | 5.43 | 1.61 | 3.70 | 7.04 | 5.22 | 0.00 | 3.33 |
| Copenhagen | 5.45 | 7.53 | 7.29 | 6.12 | 8.33 | 3.48 | 7.55 | 2.38 |
| Milan | 6.75 | 2.02 | 5.92 | 0.00 | 4.44 | 9.13 | 2.45 | 5.71 |
| Helsinki | 6.56 | 8.41 | 6.08 | 5.03 | 10.00 | 0.00 | 9.18 | 1.43 |
| Dublin | 6.06 | 1.25 | 7.10 | 10.00 | 0.00 | 2.17 | 10.00 | 3.81 |
| Zurich | 0.00 | 10.00 | 10.00 | 1.70 | 5.70 | 1.30 | 8.78 | 7.14 |
| Warsaw | 10.00 | 7.30 | 0.00 | 3.82 | 9.63 | 0.87 | 9.39 | 0.00 |

## 3. Pareto graph and Pareto Set

An alternative i **dominates** alternative j if $\bar{x}_{ik} \ge \bar{x}_{jk}$ for every criterion k and $\bar{x}_{ik} > \bar{x}_{jk}$ for at least one k. The **Pareto set** consists of all non-dominated alternatives.

After checking all 12 × 12 = 144 pairwise comparisons, the Pareto set contains **11 alternatives**. Vienna dominates Lisbon, so the Pareto Grapgh is:

![pareto_graph.png](pareto-graph.png)

Thus, Pareto Set is [Berlin, Amsterdam, Barcelona, Vienna, Prague, Copenhagen, Milan, Helsinki, Dublin, Zurich, Warsaw]

Since we have 8 criteria and only 11 alternatives, each city exhibits a unique trade-off profile, and no city is uniformly dominated by another across all criteria simultaneously. For example, Warsaw has the best (lowest) cost of living but the worst student-friendliness score; Dublin has the highest English proficiency and closest campus distance but the most expensive tuition. These inherent trade-offs ensure that every alternative remains Pareto optimal.

## 4. Selecting the Best Alternative

### 4.1 Weighted Linear Combination (WLC)

The WLC score for each alternative is computed as

$$
S_i = \sum_{j=1}^{8} w_j \cdot \bar{x}_{ij}
$$

| Rank | City | WLC Score |
|------|-------------|-----------|
| 1 | Vienna | 7.3473 |
| 2 | Prague | 6.8500 |
| 3 | Berlin | 6.7398 |
| 4 | Helsinki | 6.4265 |
| 5 | Copenhagen | 6.3323 |
| 6 | Warsaw | 6.0942 |
| 7 | Amsterdam | 6.0380 |
| 8 | Barcelona | 5.1087 |
| 9 | Milan | 4.9885 |
| 10 | Zurich | 4.7368 |
| 11 | Dublin | 4.6129 |

The WLC winner is **Vienna** with a score of 7.3473.

### 4.2 Weighted Distance to the Ideal Point

The ideal point is $\mathbf{x}^* = (10,\, 10,\, \ldots,\, 10)$. The weighted Euclidean distance is

$$
d_i = \sqrt{\sum_{j=1}^{8} w_j \cdot (x^*_j - \bar{x}_{ij})^2}
$$

The alternative with the *smallest* distance is preferred.

| Rank | City | Distance |
|------|-------------|----------|
| 1 | Vienna | 3.0176 |
| 2 | Copenhagen | 4.0502 |
| 3 | Berlin | 4.1502 |
| 4 | Amsterdam | 4.5899 |
| 5 | Prague | 4.6337 |
| 6 | Helsinki | 4.6576 |
| 7 | Milan | 5.6143 |
| 8 | Barcelona | 5.6641 |
| 9 | Warsaw | 5.7387 |
| 10 | Dublin | 6.3905 |
| 11 | Zurich | 6.6053 |

The distance-to-ideal winner is **Vienna** with a distance of 3.0176.

### 4.3 Social Choice Rules

#### 4.3.1 Scoring Rule: Weighted Borda Count

For each criterion the 11 Pareto-optimal alternatives are ranked from best to worst. The best alternative receives $n - 1 = 10$ points, the second-best $9$, and so on down to $0$. Points are then multiplied by the criterion weight and summed:

$$
B_i = \sum_{j=1}^{8} w_j \cdot r_{ij}, \quad r_{ij} \in \{0,\, 1,\, \ldots,\, 10\}
$$

| Rank | City | Borda Score |
|------|-------------|-------------|
| 1 | Prague | 6.3500 |
| 2 | Vienna | 6.1000 |
| 3 | Berlin | 5.8000 |
| 4 | Warsaw | 5.7000 |
| 5 | Helsinki | 5.4000 |
| 6 | Amsterdam | 5.1500 |
| 7 | Copenhagen | 4.6500 |
| 8 | Barcelona | 4.3500 |
| 9 | Zurich | 4.3000 |
| 10 | Milan | 3.9000 |
| 11 | Dublin | 3.6000 |

The Borda winner is **Prague** with 6.3500 weighted points.

#### 4.3.2 Rule Based on Majority Relations: Copeland's Rule

For each ordered pair $(i,\, j)$, alternative $i$ beats $j$ in a weighted majority comparison if

$$
\sum_{\{k \mid \bar{x}_{ik} > \bar{x}_{jk}\}} w_k \;>\; \sum_{\{k \mid \bar{x}_{jk} > \bar{x}_{ik}\}} w_k
$$

The Copeland score of $i$ equals the number of alternatives it beats minus the number that beat it. A higher score indicates a stronger alternative.

| Rank | City | Copeland Score |
|------|-------------|----------------|
| 1 | Warsaw | 8 |
| 2 | Berlin | 6 |
| 3 | Prague | 6 |
| 4 | Helsinki | 6 |
| 5 | Vienna | 2 |
| 6 | Amsterdam | −2 |
| 7 | Copenhagen | −2 |
| 8 | Barcelona | −4 |
| 9 | Zurich | −4 |
| 10 | Milan | −6 |
| 11 | Dublin | −10 |

The Copeland winner is **Warsaw** with a net score of 8.

#### 4.3.3 Rule Based on the Tournament Matrix: Simpson Procedure

The tournament matrix T is an n × n binary matrix where $T_{ij} = 1$ if alternative i beats j in a weighted majority comparison (see the Copeland section above for the definition).

The Simpson Procedure assigns each alternative a score equal to its **worst defeat margin** — the maximum margin by which any opponent beats it. The margin between j and i is:

$$
m(j, i) = \sum_{\{k \mid \bar{x}_{jk} > \bar{x}_{ik}\}} w_k - \sum_{\{k \mid \bar{x}_{ik} > \bar{x}_{jk}\}} w_k
$$

The Simpson score of i is $\max_j m(j, i)$. The alternative with the **smallest** Simpson score wins — its worst defeat is the least severe.

| Rank | City | Simpson Score |
|------|-------------|---------------|
| 1 | Prague | 0.1000 |
| 2 | Warsaw | 0.2000 |
| 3 | Helsinki | 0.3000 |
| 4 | Barcelona | 0.4000 |
| 5 | Berlin | 0.4000 |
| 6 | Amsterdam | 0.4000 |
| 7 | Zurich | 0.4000 |
| 8 | Vienna | 0.4000 |
| 9 | Copenhagen | 0.5000 |
| 10 | Milan | 0.6000 |
| 11 | Dublin | 0.7000 |

The Simpson winner is **Prague** with a score of 0.1000, meaning its worst defeat margin is only 0.10 — the smallest among all Pareto-optimal cities.

## 5. Results

| Method | Winner |
|--------------------------------|----------------|
| Weighted Linear Combination | Vienna |
| Distance to Ideal Point | Vienna |
| Weighted Borda Count | Prague |
| Copeland's Rule | Warsaw |
| Simpson Procedure (Minimax) | Prague |

The results reveal an interesting divergence between aggregation approaches. **Vienna** wins convincingly in both numerical methods (WLC score 7.3473, distance to ideal 3.0176), confirming that it has the best overall balanced profile across all weighted criteria.

However, the social choice rules show a different result. **Prague** wins the Borda Count (6.3500) and the Simpson Procedure (worst defeat margin of only 0.10), while **Warsaw** leads in Copeland's Rule with a net score of 8. This divergence occurs because:

- **Vienna** excels at the weighted sum but does not dominate many cities in direct pairwise head-to-head comparisons — it only beats 6 out of 10 opponents (Copeland score of 2).
- **Warsaw** and **Prague** have strong pairwise performance: Warsaw beats 9 out of 10 opponents, and Prague's defeats are always by narrow margins.
- **Prague** is the most "robust" choice — its worst pairwise loss is only 0.10, meaning no city decisively outperforms it.

The Pareto analysis shows that 11 out of 12 cities are non-dominated (Lisbon is dominated by Vienna). With 8 criteria, each city has a unique trade-off profile.

The WLC method ranks **Vienna** first (7.3473), followed by **Prague** (6.8500) and **Berlin** (6.7398). The distance-to-ideal method confirms Vienna's lead (3.0176), with **Copenhagen** (4.0502) and **Berlin** (4.1502) next.

The divergence between methods is itself an important finding: it shows that the "best" city depends on the decision-maker's philosophy. If one values overall weighted performance, **Vienna** is the clear choice. If one prioritises robustness in head-to-head comparisons, **Prague** or **Warsaw** are preferable.

**Vienna** and **Prague**, which coincide with my initial expectations, because I paid attention to the financial aspect of the choice.

## Appendix

All calculations were performed using a Python 3 script `solution.ipynb` with the `numpy` and `pandas` library. The source code is attached alongside this report.
