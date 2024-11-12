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

1、pdf所有内容转化成文本（用ocr），提取2个indicator（识别关键词出现次数，检索）
2、pdf表格通过gmft提出来，metadata，text embedding model把元数据变成向量形式，与自己的数据库比较余弦相似度，给每个indicator匹配五个相似度最高的table，然后连接openai api
提取12个indicator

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

* **Data Analysis and Insights:** 

![Data Description](<a href="https://sm.ms/image/PLbkiTBsVqFlzRv" target="_blank"><img src="https://s2.loli.net/2024/11/10/PLbkiTBsVqFlzRv.png" ></a>)

> The table provides summary statistics for several variables related to ESG (Environmental, Social, and Governance) scores and financial metrics across 16 records. The variables include:

> > Year - Indicates the year of the data record.

> > Score E - Environmental score.

> > Score S - Social score.

> > Score G - Governance score.

> > Total ESG Score - Combined ESG score.

> > ROE - Return on Equity.

> > Net Profit Margin - Net profit as a percentage of revenue.

> > Asset-Liability Ratio - Ratio of assets to liabilities, indicating financial stability.

> > PE - Price-to-Earnings ratio.

> **Insights:**

> > **Yearly Data:** The data spans from 2019 to 2023, with the median and most frequent data year being 2023, suggesting a recent concentration of observations.

> > **ESG Scores:**

> > > Score E (Environmental) and Score S (Social) have high means of 8.00 and 8.25, with maximum scores of 10, indicating strong environmental and social performance.

> > > Score G (Governance) has a lower average of 3.06, with a maximum of 4, suggesting governance practices are generally weaker compared to environmental and social aspects.

> > > The Total ESG Score has a mean of 6.59, showing that, overall, the companies in the dataset have moderately strong ESG scores, with some variability (standard deviation of 1.29).

> > **Financial Metrics:**

> > > ROE (Return on Equity) has a mean of 0.1129 (11.29%) with a relatively low standard deviation of 0.0647, indicating consistent profitability across companies.

> > > Net Profit Margin has an average of 0.2348 (23.48%), but there’s a wide range from 2.39% to 59.17%, showing variability in profitability.

> > > Asset-Liability Ratio has a high average of 0.8505, indicating a stable financial structure, with most companies having more assets than liabilities.

> > > PE Ratio (Price-to-Earnings) shows considerable variation, with a mean of 19.69 but a high standard deviation of 16.55. This range, from 5.91 to 66.88, reflects differing market valuations and potentially varying growth expectations.
Correlation between ESG Scores and Financial Performance:

> The high Environmental and Social Scores suggest that these companies focus significantly on environmental and social aspects. However, Governance scores are low, which may indicate an area for improvement to align better with ESG standards. The data suggests moderate profitability and stable financial ratios, which could imply that high environmental and social performance correlates with stable financial outcomes.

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

* **References:**

> Reports: [company ESG reports](https://docs.google.com/spreadsheets/d/1gMk2Z-McP5pPNWonAqaEDYFDy9CS0q0Y/edit?gid=111067792#gid=111067792)

> SGX ESG metrics: [SGX](https://cfasocietysingapore.org/wp-content/uploads/2022/07/Response-Paper-on-Starting-with-a-Common-Set-of-Core-ESG-Metrics.pdf)

> Reference: [ESGReveal: An LLM-based approach for extracting structured data from ESG reports](https://arxiv.org/html/2312.17264v1/#S1)
