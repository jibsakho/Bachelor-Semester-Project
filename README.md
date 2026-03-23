***

# Project: Joint Distribution Modeling and Synthesis of Building Energy Metadata under Small Sample Constraints.

## I. Project Background & Core Objectives

**1. Context & Challenge:**
In the building energy sector, acquiring rich building metadata (e.g., thermal parameters, envelope specifications, HVAC systems) together with detailed operational data can be expensive. We currently possess a highly valuable but small dataset ($N \approx 400$) with high dimensionality, containing a complex mix of continuous and categorical variables, as well as missing values. Nevertheless, if we can manage to understand the underlying joint distribution of this dataset, we can generate synthetic building metadata that facilitates downstream robust and generalizable building operation modeling and optimization.   

**2. Core Objectives:**
The primary goal is to develop a robust data synthesis pipeline that learns from this small dataset to generate realistic virtual building profiles. 

Critically, the pipeline must support **Two Modes of Generation**:
* **Mode A (Unconditional Generation):** Creating entirely new virtual building profiles from scratch.
* **Mode B (Conditional Generation / Smart Imputation):** Generating specific missing features given a subset of known features (e.g., given a building's basic information and socio-demographic indicators, synthesize the corresponding architectural and thermal parameters). This is quite similar to missing value imputation.

The ultimate measure of success is not just generating data, but proving its validity. The primary analytical task of this project is to use statistical metrics and proper visual demonstrations to prove that the generated virtual data strictly aligns with the real data across both **marginal distributions** (individual variables) and **joint distributions** (complex interactions between multiple variables).

---

## II. Task Workflow & Methodology Exploration


**Step 1: Data Preprocessing & Dependency Discovery**
* **Task:** Clean the mixed-type data and handle initial missing values to establish a baseline. Extract feature importance to understand which variables strongly influence others. This can already be a warm-up of the subsequent joint modeling.
* **Tools/Methods:** Random Forest-based imputation (e.g., MissForest via `scikit-learn`) to robustly handle initial missingness and capture non-linear relationships.

**Step 2: Joint Distribution Modeling (The Core Exploration)**
There can be two types of paths, I do recommend try the engineering path first, and leave he more exploratory one as a bonus if you are interested:
* **The Engineering Path:** Using dimensionality reduction for mixed data (e.g., FAMD via the `prince` library) to find building "archetypes" via clustering, followed by localized generation using Kernel Density Estimation (KDE) or Copulas (via the `sdv` library) within each cluster.
* **The Research/Exploratory Path (Probabilistic Generative Models):** Exploring methods that theoretically handle dependency, clustering, and imputation all at once. Methods include **Bayesian Networks with Latent Variables** or **Latent Profile Analysis (LPA)**. You could alsofind in the refereces other researchers who have applied these methods to similar problems. While these are mathematically elegant for exploring joint distributions and causal logic, they can be highly sensitive and difficult to optimize on a 400-sample dataset. 

**Step 3: Dual-Mode Synthesis**
* **Task:** Implement the generation scripts for both Unconditional (Mode A) and Conditional (Mode B) scenarios based on the models trained in Step 2.

**Step 4: Alignment Verification (Crucial)**
* **Task:** Develop the evaluation suite to measure the distance between the real and synthesized datasets.
* **Tools/Methods:** Statistical tests (e.g., Kolmogorov-Smirnov for marginals), correlation matrix comparisons, and high-dimensional visualization (e.g., overlapping PCA/UMAP scatter plots, pairplots using `seaborn` or `plotly`).

---

## III. Expected Deliverables

By the end of the semester, the student is expected to deliver the following:

1.  **The Pipeline:** A clean, well-documented, object-oriented codebase capable of executing both Mode A (from scratch) and Mode B (conditional) data generation.
2.  **Final presentation:**  It should include:
    * Clear explanation of the pipeline architecture and methodology.
    * Statistical metrics comparing original vs. generated data.
    * High-quality visual plots demonstrating the alignment of both marginal and joint distributions.
    * An analysis of the underlying "Building Archetypes" discovered during the modeling phase.
3.  **(Bonus) A "Physical Sanity Check" Script:** An automated filter that flags or rejects generated samples that violate basic physical/logical rules (e.g., a building generated with a freezing climate zone but zero heating equipment). I can help with defining this according to your joint model

## IV. Useful References 
1. Dataset used in this study (The first link gives you all the raw data we use in this project, you could find more report and documentation of it. Fill in the form in the second link with your EPDL account if you want to check the raw time series operational data): https://neea.org/residential-building-stock-assessment/ 
https://neea.org/northwest-end-use-load-research-project/#:~:text=As%20the%20first%20large-scale%20study%20of%20its%20kind,customers%20use%20power%20in%20their%20homes%20and%20businesses.

2. BUILDING STOCK MODELLING USING K-PROTOTYPE. https://orca.cardiff.ac.uk/id/eprint/167771/1/1-s2.0-S0378778824002275-main.pdf

3. DATA-DRIVEN BUILDING ARCHETYPES FOR URBAN BUILDING ENERGY MODELLING. https://www.sciencedirect.com/science/article/pii/S0360544219308370

4. EXPLAINING THE ENERGY PERFORMANCE GAP WITH A LATENT PROFILE ANALYSIS. https://hal.science/hal-03894155v1/preview/Explaining%20the%20Energy%20Performance%20Gap%20with%20a%20Latent%20Profile%20Analysis.pdf

5. AI-ENABLED BUILDING ENERGY MODEL GENERATION AND DOMAIN RANDOMIZATION FOR CONTROL POLICY LEARNING. https://www.sciencedirect.com/science/article/abs/pii/S0360132325012855 


***
