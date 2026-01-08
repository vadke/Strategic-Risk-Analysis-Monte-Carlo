# 🎲 Strategic Investment & Risk Analysis (Monte Carlo)

## 📌 Business Overview
**GreenFleet Motors** faced two critical strategic decisions involving high uncertainty and capital risk:
1.  **Resource Acquisition:** Whether to invest in a Lithium mining site with uncertain yield (Rich, Moderate, or Dry).
2.  **Capacity Planning:** Determining the optimal size for a new EV manufacturing plant given volatile 5-year demand forecasts.

**Objective:** Maximize Expected Net Present Value (NPV) while quantifying the probability of financial loss.

## 📊 Methodology

### Part 1: Lithium Investment (Decision Trees & Bayesian Inference)
We utilized **PrecisionTree** to model the decision flow.
* **Technique:** Calculated **Posterior Probabilities** using Bayesian Updating to evaluate if a geological survey (costing $0.3M) was worth the investment.
* **Value of Information:**
    * **EVPI (Expected Value of Perfect Information):** $0.45M.
    * **EVI (Expected Value of Sample Information):** $0.17M.
* **Decision:** Since the cost of the survey ($0.3M) exceeded its statistical value ($0.17M), the optimal strategy was to **skip the survey** and proceed directly with the investment based on risk-adjusted potential.

### Part 2: EV Production Capacity (Monte Carlo Simulation)
We utilized **@RISK** to simulate 10,000 demand scenarios over a 5-year horizon.
* **Modeling:** Modeled year-over-year demand as a correlated Normal Distribution with a standard deviation of 2,500 units.
* **Scenarios Tested:** Capacity options ranging from 10,000 to 50,000 units.
* **Risk Profile:** Evaluated the "5th Percentile Risk" (Worst-case scenario) vs. "Mean Expected Profit."

## 📈 Key Results
1.  **Optimal Capacity:** A capacity of **30,000 units** was identified as the global optimum.
    * *Upside:* Captured 83% of potential market demand.
    * *Downside Protection:* Minimized the risk of "idle capacity costs" in low-demand years.
2.  **Financial Impact:** This strategy yielded an Expected 5-Year Profit of **$883M**, outperforming the aggressive (40k units) and conservative (20k units) strategies.
3.  **Risk Quantification:** The simulation revealed a significant "Cliff Edge" effect—increasing capacity beyond 35,000 units drastically increased the probability of loss without proportional profit gains.

## 🛠 Tools Used
* **Software:** Microsoft Excel, Palisade Decision Tools Suite.
* **@RISK:** For Monte Carlo Simulation and continuous probability distributions.
* **PrecisionTree:** For multi-stage Decision Tree analysis.
* **Concepts:** Bayesian Statistics, EVSI/EVPI, Sensitivity Analysis (Tornado Charts).

## 📂 Project Structure
* `Team 9 Case - 1 PPT-1.pptx`: Executive presentation of the risk profile and final recommendations.
* `Case Study V1.docx`: Full problem statement and constraints.
* `Excel Models`: Raw simulation data and decision tree calculations.
