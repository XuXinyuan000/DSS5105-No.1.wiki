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