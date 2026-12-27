# 🌱 Sugarcane Development Scheme Analysis and Agricultural Resource Optimization System

## 📌 Project Overview

The Sugarcane Development Scheme Analysis and Agricultural Resource Optimization System is an AI-driven agricultural analytics and optimization project designed to evaluate sugarcane cultivation performance, production growth, biological pest-control coverage and financial resource utilization.

The system integrates Machine Learning, Keras-based scenario modelling, Artificial Immune System (AIS) and Particle Swarm Optimization (PSO) to analyse agricultural indicators, estimate hypothetical agricultural outcomes and identify efficient resource allocation strategies.

The project aims to support data-driven agricultural planning, improve resource utilization, enhance sugarcane productivity and promote sustainable agricultural development through computational intelligence techniques.

---

## 🎯 Project Objectives

- Analyse historical sugarcane development scheme performance.
- Evaluate agricultural area coverage and production growth.
- Analyse physical and financial resource utilization.
- Estimate agricultural outcomes under different hypothetical scenarios.
- Evaluate sugarcane productivity and expenditure efficiency.
- Implement Artificial Immune System (AIS) for agricultural optimization.
- Implement Particle Swarm Optimization (PSO) for resource allocation.
- Compare baseline and optimized agricultural performance.
- Generate comprehensive performance reports and visualizations.
- Support data-driven agricultural planning and sustainability.

---

## 📊 Dataset Information

**Dataset Name:** `sugarcane_development_scheme_2012.csv`

The dataset contains agricultural development indicators associated with sugarcane cultivation, production, biological pest-control activities and financial allocation.

### Dataset Attributes

| Attribute | Description |
|---|---|
| S.No | Serial number of the agricultural component |
| Components | Sugarcane development scheme indicator |
| 2009-10 (up to March 2010) | Recorded agricultural performance |
| 2010-11 (Estimated) | Estimated agricultural performance |

### Important Agricultural Indicators

| Indicator | Unit | 2009–10 | 2010–11 Estimated |
|---|---|---:|---:|
| Area Coverage | Lakh Hectares | 2.932 | 3.36 |
| Cane Production | Lakh Metric Tonnes | 297.58 | 346.28 |
| Physical Parasite Release | Hectares | 10250 | 10750 |
| Financial Parasite Release | Lakh Rupees | 5.48 | 5.45 |

---

## 🧠 Algorithms Used

### 1. Linear Regression

Linear Regression implements a mathematical relationship between hypothetical agricultural resource changes and corresponding agricultural outcomes.

**Applications:**

- Agricultural scenario estimation
- Production analysis
- Resource utilization assessment
- Comparative performance evaluation

### 2. Keras Linear Dense Model

A TensorFlow/Keras model implements the agricultural scenario-estimation equation using a linear dense layer.

**Applications:**

- Agricultural outcome estimation
- Resource allocation scenario evaluation
- Numerical scenario verification
- Model comparison

### 3. Artificial Immune System (AIS)

Artificial Immune System is a bio-inspired optimization algorithm based on the adaptive mechanisms of the biological immune system.

The implementation uses Clonal Selection to identify resource allocation strategies that maximize agricultural performance under predefined constraints.

**AIS operations:**

- Antibody initialization
- Affinity evaluation
- Antibody selection
- Clonal expansion
- Affinity-based hypermutation
- Antibody replacement
- Immune memory preservation
- Optimization convergence

### 4. Particle Swarm Optimization (PSO)

Particle Swarm Optimization is a population-based optimization algorithm inspired by the collective behaviour of birds and fish.

The algorithm identifies resource allocation strategies through iterative particle position and velocity updates.

**PSO operations:**

- Particle initialization
- Velocity initialization
- Fitness evaluation
- Personal best calculation
- Global best calculation
- Adaptive inertia weight
- Position and velocity updates
- Constraint enforcement
- Optimization convergence

---

## ⚙️ System Architecture

```mermaid
flowchart TD

    A[Sugarcane Development Dataset] --> B[Data Preprocessing]

    B --> C[Feature Engineering]

    C --> D[Agricultural Performance Analysis]

    D --> E[Linear Regression Scenario Model]

    D --> F[Keras Scenario Model]

    E --> G[Artificial Immune System]

    F --> G

    E --> H[Particle Swarm Optimization]

    F --> H

    G --> I[Resource Optimization]

    H --> I

    I --> J[Performance Evaluation]

    J --> K[Agricultural Scenario Predictions]

    J --> L[Graphs and CSV Reports]

    K --> M[Decision Support System]

    L --> M
```

---

## 🔄 Project Workflow

1. Import the sugarcane development dataset.
2. Clean and preprocess agricultural records.
3. Handle missing values and duplicate records.
4. Extract agricultural development indicators.
5. Calculate historical performance changes.
6. Evaluate agricultural productivity.
7. Calculate financial resource utilization.
8. Construct Linear Regression and Keras scenario models.
9. Define agricultural resource constraints.
10. Implement Artificial Immune System optimization.
11. Implement Particle Swarm Optimization.
12. Evaluate hypothetical agricultural scenarios.
13. Compare baseline and optimized performance.
14. Generate graphs, predictions and CSV reports.
15. Save model and configuration files.

---

## 📈 Performance Visualization

### Agricultural Scenario Model Accuracy Graph

![Agricultural Model Performance](accuracy_graph.png)

The accuracy graph illustrates the agreement between the Linear Regression and Keras scenario models and the expected mathematical scenario outputs.

This visualization helps verify the consistency of the agricultural scenario-estimation models.

**Note:** The graph represents scenario agreement and does not establish real-world agricultural forecasting accuracy.

---

## 🌾 Agricultural Performance Analysis

The system calculates the percentage change in agricultural indicators using the following equation:

```text
Percentage Change =
((Estimated Value - Previous Value) / Previous Value) × 100
```

### Dataset Performance Summary

| Agricultural Indicator | Percentage Change |
|---|---:|
| Area Coverage | +14.60% |
| Cane Production | +16.37% |
| Physical Parasite Release | +4.88% |
| Financial Parasite Release | -0.55% |

The analysis indicates an estimated increase in cultivation area and cane production, accompanied by a small reduction in financial allocation for parasite release.

---

## 📐 Mathematical Formulation

### Agricultural Productivity

```text
Agricultural Productivity =
Total Cane Production / Total Cultivation Area
```

### Financial Resource Utilization

```text
Financial Allocation per Release Hectare =
(Financial Allocation × 100000) / Physical Release Area
```

### Agricultural Scenario Estimation

```text
Estimated Agricultural Value =
Baseline Agricultural Value × (1 + Assumed Change Rate)
```

### Assumed Production Response

```text
Production Growth =
0.65 × Area Growth
+ 0.25 × Physical Release Growth
+ 0.10 × Financial Allocation Change
```

The coefficients represent hypothetical planning assumptions rather than statistically established agricultural relationships.

### Multi-Objective Optimization Function

```text
Fitness =
0.60 × Production Growth
+ 0.20 × Productivity Growth
+ 0.20 × Cost per Release Hectare Reduction
```

The objective function aims to balance agricultural production improvement, productivity growth and efficient financial resource utilization.

---

## 🧬 Artificial Immune System Configuration

| Parameter | Value |
|---|---:|
| Population Size | 60 |
| Generations | 150 |
| Selected Antibodies | 15 |
| Clone Factor | 8 |
| Mutation Rate | 0.08 |
| Random Replacement Rate | 15% |
| Optimization Method | Clonal Selection |
| Random Seed | 42 |

### AIS Optimization Objectives

- Improve sugarcane production.
- Maintain biological pest-control coverage.
- Improve agricultural resource efficiency.
- Reduce financial allocation per release hectare.
- Identify feasible resource allocation strategies.

---

## 🐦 Particle Swarm Optimization Configuration

| Parameter | Value |
|---|---:|
| Swarm Size | 60 |
| Maximum Iterations | 150 |
| Decision Dimensions | 3 |
| Maximum Inertia Weight | 0.9 |
| Minimum Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.7 |
| Social Coefficient | 1.7 |
| Velocity Limit Fraction | 0.20 |
| Random Seed | 42 |

### PSO Velocity Update

```text
V(t+1) = W × V(t)
       + C1 × R1 × (PBest - X(t))
       + C2 × R2 × (GBest - X(t))
```

### PSO Position Update

```text
X(t+1) = X(t) + V(t+1)
```

### PSO Optimization Objectives

- Identify efficient agricultural resource allocations.
- Maximize the defined agricultural performance score.
- Evaluate resource allocation trade-offs.
- Maintain agricultural coverage constraints.
- Improve financial resource efficiency.

---

## 📏 Agricultural Optimization Constraints

The AIS and PSO algorithms use identical illustrative planning constraints.

| Decision Variable | Minimum Change | Maximum Change |
|---|---:|---:|
| Cultivation Area | 0% | +12% |
| Physical Parasite Release | 0% | +15% |
| Financial Allocation | -5% | +5% |

Additional constraints include:

- Physical release coverage must not decrease relative to cultivation area.
- Financial allocation per release hectare must not exceed the estimated baseline.
- Agricultural resource values must remain non-negative.
- Optimized resource allocations must remain within predefined decision bounds.

---

## 📋 Evaluation Metrics

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |
| MAPE | Mean Absolute Percentage Error |
| Scenario Agreement | Agreement with expected scenario equation |
| AIS Affinity | Multi-objective AIS optimization score |
| PSO Fitness | Multi-objective PSO optimization score |

### Scenario Agreement Calculation

```text
MAPE = Mean(Absolute((Actual - Estimated) / Actual)) × 100

Scenario Agreement = Max(0, 100 - MAPE)
```

Near-perfect scenario agreement indicates consistency with the implemented mathematical equation, not validated predictive performance on unseen real-world agricultural data.

---

## 📂 Project Directory Structure

```text
Sugarcane Development Scheme Analysis and Agricultural Resource Optimization System/
│
├── sugarcane_development_scheme_2012.csv
│
├── model.h5
├── model.pkl
├── config.yaml
├── config.json
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── results.csv
├── results_graph.png
├── predictions.csv
├── predictions_graph.png
├── model_metrics.csv
├── scenario_productivity.csv
├── productivity_graph.png
├── evaluation_summary.json
│
├── ais_model.h5
├── ais_model.pkl
├── ais_config.yaml
├── ais_config.json
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_results.csv
├── ais_results_graph.png
├── ais_predictions.csv
├── ais_predictions_graph.png
├── ais_convergence.csv
├── ais_convergence_graph.png
├── ais_model_metrics.csv
├── ais_productivity.csv
├── ais_productivity_graph.png
├── ais_best_antibody.csv
├── ais_evaluation_summary.json
│
├── pso_model.h5
├── pso_model.pkl
├── pso_config.yaml
├── pso_config.json
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_results.csv
├── pso_results_graph.png
├── pso_predictions.csv
├── pso_predictions_graph.png
├── pso_convergence.csv
├── pso_convergence_graph.png
├── pso_model_metrics.csv
├── pso_productivity.csv
├── pso_productivity_graph.png
├── pso_best_particle.csv
├── pso_evaluation_summary.json
│
└── README.md
```

---

## 📦 Technologies Used

| Technology | Application |
|---|---|
| Python | Core programming language |
| Pandas | Data preprocessing and manipulation |
| NumPy | Numerical computations |
| Scikit-learn | Regression and performance evaluation |
| TensorFlow | Computational modelling framework |
| Keras | Agricultural scenario modelling |
| Matplotlib | Graph generation |
| Seaborn | Statistical visualization |
| Joblib | Model serialization |
| HDF5 | Model storage |
| PyYAML | Configuration management |
| JSON | Structured configuration and reporting |
| AIS | Bio-inspired resource optimization |
| PSO | Swarm intelligence optimization |

---

## 💻 Installation

### Step 1: Clone the Repository

```bash
git clone <repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd "Sugarcane Development Scheme Analysis and Agricultural Resource Optimization System"
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn joblib pyyaml h5py jupyter
```

### Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 🚀 Project Execution

Execute the project code in the following order:

### Phase 1: Baseline Model Generation

Run the baseline agricultural scenario-modelling code to generate:

- `model.h5`
- `model.pkl`
- `config.yaml`
- `config.json`

### Phase 2: Baseline Performance Analysis

Run the visualization and evaluation code to generate:

- Accuracy graph
- Heatmap
- Comparison graph
- Agricultural performance results
- Scenario predictions
- Productivity analysis

### Phase 3: Artificial Immune System

Execute the AIS optimization code to generate optimized agricultural resource allocation results.

All AIS-generated files use the `ais_` prefix.

### Phase 4: Particle Swarm Optimization

Execute the PSO optimization code to generate optimized agricultural resource allocation results.

All PSO-generated files use the `pso_` prefix.

### Phase 5: Results Interpretation

Evaluate generated CSV files, optimization scores, agricultural productivity indicators and convergence graphs to compare the optimization approaches.

---

## 🔍 Loading Saved Models

### Load the PKL Model

```python
import joblib

model_bundle = joblib.load("model.pkl")

model = model_bundle["model"]

print(model_bundle.keys())
```

### Load the H5 Model

```python
from tensorflow.keras.models import load_model

model = load_model(
    "model.h5",
    compile=False
)

model.summary()
```

### Load the AIS Optimized Model Bundle

```python
import joblib

ais_bundle = joblib.load("ais_model.pkl")

print("Best Antibody:", ais_bundle["best_antibody"])

print("Best Affinity:", ais_bundle["best_affinity"])

print("Optimized Values:", ais_bundle["optimized_values"])
```

### Load the PSO Optimized Model Bundle

```python
import joblib

pso_bundle = joblib.load("pso_model.pkl")

print("Best Particle:", pso_bundle["best_particle"])

print("Best Fitness:", pso_bundle["best_fitness"])

print("Optimized Values:", pso_bundle["optimized_values"])
```

---

## 🔮 Example Agricultural Scenario Prediction

```python
import numpy as np
import joblib

model_bundle = joblib.load("model.pkl")

model = model_bundle["model"]

scenario = np.array([
    [0.05, 0.10, 0.04, -0.03]
])

prediction = model.predict(scenario)

print("Agricultural Scenario Prediction:")

for name, value, unit in zip(
    model_bundle["output_names"],
    prediction[0],
    model_bundle["output_units"]
):
    print(f"{name}: {value:.4f} {unit}")
```

The example represents:

- 5% increase in cultivation area
- 10% assumed increase in cane production
- 4% increase in physical parasite release
- 3% reduction in financial allocation

These input changes represent a hypothetical planning scenario rather than a validated future forecast.

---

## 📊 Generated Output Reports

| Output File | Description |
|---|---|
| `accuracy_graph.png` | Baseline scenario agreement visualization |
| `heatmap.png` | Normalized agricultural performance heatmap |
| `comparison_graph.png` | Baseline scenario model comparison |
| `results.csv` | Agricultural performance analysis |
| `results_graph.png` | Agricultural performance visualization |
| `predictions.csv` | Hypothetical agricultural scenario estimates |
| `predictions_graph.png` | Scenario prediction visualization |
| `ais_results.csv` | AIS resource optimization results |
| `ais_convergence_graph.png` | AIS optimization convergence |
| `ais_best_antibody.csv` | Optimal AIS decision variables |
| `pso_results.csv` | PSO resource optimization results |
| `pso_convergence_graph.png` | PSO optimization convergence |
| `pso_best_particle.csv` | Optimal PSO decision variables |
| `ais_productivity.csv` | AIS productivity analysis |
| `pso_productivity.csv` | PSO productivity analysis |

---

## ⭐ Key Features

- Automated agricultural data preprocessing
- Sugarcane cultivation performance analysis
- Production growth assessment
- Agricultural productivity evaluation
- Financial resource utilization analysis
- Linear Regression scenario modelling
- TensorFlow/Keras scenario modelling
- AIS-based agricultural optimization
- PSO-based agricultural optimization
- Multi-objective fitness evaluation
- Agricultural resource constraint enforcement
- Hypothetical scenario predictions
- Automated model serialization
- YAML and JSON configuration generation
- CSV-based analytical reporting
- High-resolution graph generation
- Reproducible optimization experiments

---

## 🌍 Real-World Applications

- Agricultural development scheme evaluation
- Sugarcane industry performance assessment
- Government agricultural resource planning
- Agricultural expenditure analysis
- Sustainable cultivation planning
- Biological pest-control resource management
- Agricultural productivity assessment
- Rural development research
- Agricultural policy decision-support systems
- Sugar industry planning

The current implementation serves as a prototype for these applications and requires further empirical validation before operational deployment.

---

## 🚧 Project Limitations

- The dataset contains only four agricultural indicators.
- Only two financial years are available.
- The second financial year contains estimated rather than confirmed actual values.
- The dataset is insufficient for reliable historical forecasting.
- Synthetic scenarios do not represent independently observed agricultural records.
- Production-response coefficients and optimization weights are illustrative assumptions.
- AIS and PSO optimize the predefined mathematical objective rather than empirically validated agricultural outcomes.
- Scenario agreement must not be interpreted as real-world model accuracy.
- A rigorous AIS versus PSO comparison requires equivalent fitness-evaluation budgets, execution-time measurements and repeated experiments.

---

## 🔮 Future Scope

- Incorporate additional historical sugarcane production records.
- Integrate district-wise and state-wise agricultural datasets.
- Include rainfall, temperature and soil-quality indicators.
- Incorporate irrigation and water consumption information.
- Integrate satellite imagery for cultivation monitoring.
- Develop validated machine learning forecasting models.
- Implement time-series agricultural production forecasting.
- Develop hybrid AIS-PSO optimization algorithms.
- Implement multi-objective Pareto optimization.
- Integrate geographic information systems (GIS).
- Develop an interactive agricultural analytics dashboard.
- Implement real-time agricultural resource monitoring.
- Deploy the system as a cloud-based decision-support platform.

---

## 🏆 Expected Outcomes

The system provides:

- Agricultural development performance assessments
- Quantitative evaluation of sugarcane development indicators
- Estimates of agricultural productivity under different assumptions
- Feasible resource allocation strategies
- AIS and PSO optimization convergence reports
- Agricultural resource efficiency evaluations
- Automated visual and tabular reporting
- A computational framework for sustainable agricultural planning

---

## 📝 Conclusion

The Sugarcane Development Scheme Analysis and Agricultural Resource Optimization System demonstrates the integration of agricultural analytics, scenario modelling and nature-inspired optimization techniques.

By combining Linear Regression, TensorFlow/Keras, Artificial Immune System and Particle Swarm Optimization, the system provides a structured framework for evaluating sugarcane production, cultivation performance and agricultural resource allocation.

The implementation demonstrates how computational intelligence techniques can support hypothetical agricultural planning and resource optimization. With additional historical data, empirically validated response models and realistic agricultural constraints, the framework can be extended into a more comprehensive agricultural forecasting and decision-support system.

---

## 👨‍💻 Author

**Sagnik Patra**

Artificial Intelligence | Machine Learning | Data Science | Computational Intelligence

---

## 🏷️ Keywords

Artificial Intelligence, Machine Learning, Sugarcane Development, Agricultural Analytics, Resource Optimization, Artificial Immune System, Particle Swarm Optimization, Clonal Selection, Linear Regression, TensorFlow, Keras, Sustainable Agriculture, Agricultural Productivity, Computational Intelligence, Scenario Modelling, Data Visualization.

---

## ⭐ Support

If you find this project useful, consider giving the repository a star on GitHub.
