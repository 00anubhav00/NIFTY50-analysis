
🎯 Objective
To analyze historical NIFTY 50 index data and uncover market behavior patterns by modeling return transitions between different states. The goal was to quantify how market returns move between gain, loss, and extreme volatility regimes.
⚙️ Process
Data Preparation: Collected and cleaned historical NIFTY 50 index data, engineered %Change and discretized it into rounded bins (e.g., -2.5, -2 to -1, 0 to 1, 2.5).


Feature Engineering: Created a custom categorical variable (round%Change) to classify daily returns into defined states.


Transition Modeling: Constructed a Markov transition probability matrix to capture the likelihood of moving from one return state to another.


Visualization: Designed heatmaps to display transition probabilities, with values annotated in each state-to-state transition box for interpretability.


Segmentation: Split data into normal vs abnormal movements (>2.5% or <-2.5%) to analyze extreme events separately.


Statistical Insights: Summarized total, compounded, and segmented return behaviors for comparison.


✅ Outcome
Produced a probabilistic model of market regime shifts that quantifies how NIFTY 50 transitions across volatility states.


Delivered interactive CSV datasets and visual transition maps that highlight the persistence of normal states and rarity of extreme events.


Generated insights that can be applied in risk management, trading strategy design, and volatility forecasting.


