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

ESG Information Extraction: [ESG Information Extraction](https://github.com/XuXinyuan000/DSS5105-No.1/wiki/Subgroup-A:-ESG-Information-Extraction)

# 5. Subgroup B: ESG Performance Evaluation and Analysis

ESG Performance Evaluation and Analysis: [ESG Performance Evaluation and Analysis](https://github.com/XuXinyuan000/DSS5105-No.1/wiki/Subgroup-B:-ESG-Performance-Evaluation-and-Analysis)

# 6. Technical Implementation

GitHub Repository Structure:Folder organization for ease of navigation and maintenance.

Modular Python code structure (main.py, config.py, utils.py).

API documentation and example usage.

Dockerization:Dockerfile for easy deployment.

Optional: docker-compose.yml for multi-service setups.

Unit Tests and Continuous Integration: Ensure code quality, functionality, and resilience.

# 7. Results and Insights

[Results and Future Work](https://github.com/XuXinyuan000/DSS5105-No.1/wiki/Results-and-Future-Work)

# 8. Lessons Learned

## Challenges and Solutions

**1. Key Challenges Encountered:**

* **Data Inconsistency:** ESG data from financial institutions varied widely in format, granularity, and quality, making standardization a significant challenge.

* **Solution:** Implemented a preprocessing pipeline with automated data cleaning and normalization tools to ensure consistency across datasets.

* **Scope 3 Emissions Analysis:** Limited data availability and complexity in calculating financed emissions posed obstacles.

* **Solution:** Developed proxy models to estimate financed emissions using industry benchmarks and available client data.

* **Integration of Multi-Disciplinary Expertise:** Bridging technical expertise (e.g., machine learning) with domain knowledge (e.g., ESG frameworks) required iterative adjustments to align goals.

* * Solution: Regular cross-functional meetings and a shared knowledge repository facilitated alignment and knowledge sharing.

**2. Technological Challenges:**

* Extracting meaningful insights from unstructured data such as ESG reports and PDFs was computationally intensive.

* * Solution: Leveraged advanced NLP techniques like fine-tuned BERT models and optimized OCR tools to improve extraction accuracy.

## Team Dynamics

**1. Collaboration Strategies:**

* **Communication:** Weekly stand-ups and task management tools (e.g., Trello) ensured transparency in progress and challenges.

* **Role Clarity:** Clear division of responsibilities (e.g., NLP extraction, governance analysis) reduced duplication of effort and fostered efficiency.

* **Feedback Loops:** Frequent peer reviews of models and outputs identified gaps early, enabling continuous improvement.

**2. Workflow Improvements:**

* Adopted an Agile methodology, allowing flexibility to iteratively refine the project deliverables.

* Established clear milestones for each sub-group (e.g., extraction pipeline readiness, ESG scoring framework implementation) to track progress effectively.

## Insights Gained

**1. Technical Lessons:**

* The importance of robust preprocessing in NLP tasks: Effective text cleaning and table detection dramatically improved downstream model performance.

* Scalability of models: Early consideration of modular design allowed the system to adapt to new data sources and additional ESG metrics.

**2. Non-Technical Lessons:**

* Stakeholder engagement: Understanding the diverse perspectives and expectations of financial industry stakeholders was crucial for designing relevant and impactful solutions.

* Value of cross-disciplinary expertise: Collaboration between technical experts and ESG domain specialists enriched the final outputs and ensured practical applicability.

**3. Broader Implications:**

* ESG data standardization remains a pressing industry-wide need, underlining the importance of continued advocacy for unified reporting frameworks.

* The financial industry’s pivotal role in global sustainability highlights the broader impact of improving ESG practices through innovative tools and analytics.

# 9. References and Appendix

* **References:**

> Reports: [company ESG reports](https://docs.google.com/spreadsheets/d/1gMk2Z-McP5pPNWonAqaEDYFDy9CS0q0Y/edit?gid=111067792#gid=111067792)

> SGX ESG metrics: [SGX](https://cfasocietysingapore.org/wp-content/uploads/2022/07/Response-Paper-on-Starting-with-a-Common-Set-of-Core-ESG-Metrics.pdf)

> Reference: [ESGReveal: An LLM-based approach for extracting structured data from ESG reports](https://arxiv.org/html/2312.17264v1/#S1)
