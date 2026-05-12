# Ask Me Anything: Extractive Question Answering with BERT 🤖❓

## 📌 Project Overview
This project implements an **Extractive Question Answering (QA) System** using the **BERT (Bidirectional Encoder Representations from Transformers)** model. Unlike generative AI that writes new text, this system is designed for high-precision fact-retrieval. It identifies and extracts the exact span of text within a provided context that contains the answer to a user's question.

## 📊 How it Works: Extractive QA
The model (DistilBERT fine-tuned on the SQuAD dataset) processes the relationship between a question and a context paragraph to predict the start and end positions of the answer.
1. **Context Loading:** A knowledge base is provided (e.g., facts about the Amazon Rainforest).
2. **Question Processing:** The user asks a factual question.
3. **Span Extraction:** The model highlights the specific tokens in the context that answer the query.

## 🛠️ Tech Stack
* **Language:** Python
* **Framework:** Hugging Face Transformers
* **Model:** `distilbert-base-cased-distilled-squad`
* **Deep Learning Library:** PyTorch

## 🧪 Custom QA Testing & Results
I tested the system using a detailed context paragraph about the **Amazon Rainforest**. 

### Sample Performance:
* **Q:** What is the nickname of the Amazon Rainforest?
* **A:** "Lungs of the Earth"
* **Q:** Why is it famous?
* **A:** "biodiversity"
* **Q:** Which countries does it span across?
* **A:** Brazil, Peru, Colombia, and other South American nations.

## 📈 Accuracy & Model Reflection
* **Factual Precision:** The model was **100% accurate** for the tested questions because the answers were explicitly stated in the context.
* **Inference:** BERT’s extractive nature makes it significantly more reliable than generative models for business use cases where "hallucinations" (fake information) must be avoided.
* **Sensitivity:** I observed that while BERT is excellent at extraction, its confidence score is sensitive to phrasing; using direct keywords from the text yields the highest precision.


1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/ask-me-anything-qa.git](https://github.com/your-username/ask-me-anything-qa.git)
