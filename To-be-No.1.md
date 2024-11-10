# 1. Overview

* **Project Title:** Automated ESG Data Extraction and Performance Analysis

* **Objective:** Develop a system to automate the extraction of ESG data from unstructured reports and provide insights on ESG performance within a selected industry.

* **Team Member:** Xu Xinyuan, Cheng Yexuan, Tang Yunpeng, Yan Zhifei, Liu Yiming, Cai Danni, Chen Zhaoqi, Lu Yunyi.

* **Importance:** As ESG metrics are increasingly vital for stakeholders, this project aims to standardize ESG data extraction and evaluation across companies to facilitate comparability and drive corporate sustainability.

# 2. Project Structure

* **Collaborative Phase:** Data collection, preprocessing, Front-end webpage development, Back-end modeling and visualization creation, NLP model training, and annotation for initial model training.

* **Selected industry:** Finance

* **Subgroup A:** Focus on developing the NLP-based ESG information extraction algorithm.

* **Subgroup B:** Focus on ESG performance evaluation, scoring system, and data analysis.

* Final Deliverables: Production-ready code, slide presentation, and a short video presentation.

# 3. Data Collection and Preprocessing

* **Data Sources:** ESG reports, Singapore Exchange (SGX) ESG metrics, corporate sustainability reports, etc.

> Reports: [company ESG reports](https://docs.google.com/spreadsheets/d/1gMk2Z-McP5pPNWonAqaEDYFDy9CS0q0Y/edit?gid=111067792#gid=111067792)

> SGX ESG metrics: [SGX](https://cfasocietysingapore.org/wp-content/uploads/2022/07/Response-Paper-on-Starting-with-a-Common-Set-of-Core-ESG-Metrics.pdf)

* **Data extraction:** [data processing](https://docs.google.com/spreadsheets/d/1d2Y9As5RckfwmzxoQZtiAeHOpmK4zpIbjIu-shqgSpI/edit?gid=2144499925#gid=2144499925)

# 4. Subgroup A: ESG Information Extraction

NLP Model Development:Model exploration (e.g., Named Entity Recognition, topic modeling, sentiment analysis).

Model selection and rationale.

Custom pipelines for identifying and categorizing ESG-related data.

Model Evaluation:Accuracy and reliability metrics.

Cross-validation against existing ESG standards (e.g., SGX).

Continuous learning to adapt to new reporting standards.

Optional Tasks:Multi-lingual ESG information extraction.

Greenwashing detection algorithms to flag potentially misleading claims.

# 5. Subgroup B: ESG Performance Evaluation and Analysis

* **Scoring System:** Using the PCA analysis method, the following six indicators were obtained for scoring.

> 1. Absolute emissions scope, 2. Average training hours per employee, 3. Board independence, 4. Total number of employee, 5. Total water consumption, 6. Women on the board

> > Score E: 0.5 * Absolute emissions + 0.5 * water consumption

> > Score S: Average training hours per employee

> > Score G: 0.5 * Board independence + 0.5 * Women on the board

> > Total ESG Score: 0.4 * Score E + 0.3 * Score S + 0.3 * Score G

* **Data Analysis and Insights:** Trends and patterns in ESG performance across companies.

Visualization of strengths, weaknesses, and key ESG metrics.

Reporting for Stakeholders:Dashboards with custom filters (e.g., by company or ESG component).

Auto-generated summaries and reports tailored to investor and regulatory needs.

Optional Tasks:Predictive modeling for ESG performance forecasting.

Quantitative analysis of the financial impact of ESG scores.

# 6. Technical Implementation

GitHub Repository Structure:Folder organization for ease of navigation and maintenance.

Modular Python code structure (main.py, config.py, utils.py).

API documentation and example usage.

Dockerization:Dockerfile for easy deployment.

Optional: docker-compose.yml for multi-service setups.

Unit Tests and Continuous Integration: Ensure code quality, functionality, and resilience.

# 7. Results and Insights

Analytical Findings:Insights into ESG strengths and weaknesses within the industry.

Common industry-wide challenges and areas for improvement.

Recommendations:Prioritized action items based on findings.

Potential business benefits of adopting stronger ESG practices.

Roadmap for implementing the recommendations.

# 8. Future Work

Areas for Further Research:Explore alternative data sources (news articles, social media).

Adapt the extraction model for additional ESG metrics.

Scalability: Steps for expanding the system to other industries or additional ESG metrics.

Potential Enhancements:Integrate real-time monitoring for ESG data.

Expand dashboards to include comparative performance analysis.

# 9. Lessons Learned
Challenges and Solutions:Key challenges encountered and solutions implemented.

Team Dynamics:Collaboration strategies and workflow improvements.

Insights Gained:Technical and non-technical lessons applicable to future projects.

# 10. References and Appendix

References: Cite all external resources, datasets, and ESG frameworks.

Appendix:Additional technical documentation and explanations.

ESG metrics and data dictionary.
