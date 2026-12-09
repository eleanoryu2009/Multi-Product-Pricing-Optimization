# Multi-Product Pricing & Inventory Optimization
## Overview
This project presents a mathematical optimization model designed to maximize expected profit for an e-commerce business under demand uncertainty. Real-world consumer demand is volatile and price-sensitive; thus, traditional deterministic calculus is insufficient.
## Methodology & Tech Stack
-Techniques: Grid Search Algorithm (2,116 price combinations), Monte Carlo Simulation (1,000 iterations), Value at Risk (VaR) analysis.
-Language: Python
-Key Constraint: Capital budget constraint ($10,000), Price elasticity of demand.
## Key Results
-Optimal Pricing: Product A at $34.00 and Product B at $42.00.
-Maximum Expected Profit: $11,142.00.
-Risk Assessment: The 5% VaR analysis (with 95% confidence) secures a minimum profit of $9,903.62, proving the model's robustness even in worst-case demand scenarios.
## Repository Structure
-Mathematical_Modeling_Report.pdf: The full academic-style report detailing the problem statement, formulation, and sensitivity analysis. 
-Optimization_Model_Code.ipynb.ipynb: The complete Python implementation and data visualization code.
## Sensitivity Analysis Insight
Simulating a 20% increase in consumer price sensitivity demonstrated that overall profit margins compress, highlighting the necessity of dynamic pricing strategies in highly elastic markets. Future work will incorporate non-linear demand curves and cross-price elasticity.
