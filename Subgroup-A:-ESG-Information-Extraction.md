# Overview

![image](https://github.com/user-attachments/assets/50ef9992-d73e-4241-aca5-57abb7143db7)


# 1. Converting PDF Content to Text

First, we extract all text content from the PDF document. This step involves the following sub-steps:

* **OCR (Optical Character Recognition):** If the PDF contains scanned or image-based text, OCR is used to convert images into recognizable text. Tools like Tesseract OCR or AWS Textract can handle this task, ensuring all content, even from image segments, is accurately captured.

* **Text Preprocessing:** After OCR, the text undergoes preprocessing to remove unnecessary whitespace, page breaks, and special characters, ensuring standardized formatting. This step ensures high-quality text for subsequent indicator extraction.

# 2. Extracting Key Indicators

Once the text is processed, we identify the document's relevant key indicators using the following steps:

* **Keyword Search:** Based on predefined key indicators (or a keyword list), we perform keyword searches to count the frequency of each keyword, identifying the main indicators potentially present in the document.

* **NLP Model Annotation:** We can use an NLP model (e.g., BERT, spaCy) for text tagging and Named Entity Recognition (NER) to pinpoint specific indicators with semantic relevance in the document.

# 3. Extracting Tables from the PDF

Tables in the PDF often contain critical indicator data. We use table extraction methods to isolate and prepare tables for analysis, with the following process:

* **Table Extraction Tools:** Tools such as Camelot, Tabula-py, or GMFT can be used to automate table extraction. This ensures that each table's structure and data values are preserved.

* **Generating Table Metadata:** Metadata is created for each extracted table, including location (page number and position), table title, column names, and row and column counts. These metadata are essential for identifying and contextualizing each table for the next steps.

# 4. Vectorizing Table Metadata

After extracting tables and their metadata, we convert this information into vector format for similarity matching. The process is as follows:

* **Using a Text Embedding Model:** A text embedding model (e.g., OpenAI's Embedding API or Sentence-BERT) transforms table metadata into vectors. These vectors capture semantic information, enabling similarity matching in a high-dimensional vector space.

# 5. Similarity Matching and Table Retrieval

With metadata vectors available, we search for similar tables in our database to find the most relevant ones for each indicator. The steps are:

* **Cosine Similarity Calculation:** Using a cosine similarity algorithm, we identify the most similar tables in our database, selecting five tables with the highest similarity score for each indicator. These tables represent data sources most likely aligned with each indicator.

* **Table Filtering:** Based on similarity scores, we select the top five tables, ensuring they closely relate to the key indicators. A similarity threshold can be set to refine the matching results further.

# 6. Indicator Expansion and API Integration

To gather additional indicators, we use the OpenAI API for further analysis of matched tables:

* **API Integration for Indicator Extraction:** After finding the most relevant tables, we use the OpenAI API to analyze the table content and automatically extract additional indicators. This process aims to extract up to 12 indicators, providing a broader set of features for analysis.

* **Data Integration:** The extracted indicators are combined with the original indicators to form a comprehensive indicator set for subsequent data analysis and decision-making.

# Technology Stack and Tools

> OCR: Tesseract, AWS Textract

> Table Extraction: Camelot, Tabula-py, GMFT

> Text Embedding: Sentence-BERT, OpenAI Embedding API

> Similarity Matching: Cosine Similarity Algorithm

> API Integration: OpenAI API for indicator expansion

> Select Indicators：[Select Indicators](https://github.com/XuXinyuan000/DSS5105-No.1/blob/main/Indicator_selection.html)

> Cross Validation: [Cross Validation and Confidence Score](https://github.com/XuXinyuan000/DSS5105-No.1/blob/main/Cross_Validation.ipynb)

> Reference: [ESGReveal: An LLM-based approach for extracting structured data from ESG reports](https://arxiv.org/html/2312.17264v1/#S1)
