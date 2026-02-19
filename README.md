# Ai-900-Study

AI-900 Study Workbook – Microsoft Azure AI Fundamentals
Prepared for: Hayden Daley
Use this as a standalone workbook in Word or OneNote. Paste sections as needed.
Tip: In Word, you can generate a Table of Contents from the headings (References → Table of Contents).
1) Exam at a Glance
•	Exam code: AI-900
•	Passing score: 700/1000 (scaled)
•	Typical time: ~45–60 minutes; ~40–60 questions
•	Question types: Multiple choice/response, drag-and-drop, hot area, scenario sets/case studies
•	Audience: Technical and non‑technical; no coding required
2) Skills Measured & Weighting (know these cold)
The percentages may vary by update, but the mix consistently emphasizes: 
•	Describe AI workloads & Responsible AI (≈15–20%)
•	Describe machine learning fundamentals on Azure (≈30–35%)
•	Describe Computer Vision workloads (≈15–20%)
•	Describe Natural Language Processing (NLP) workloads (≈15–20%)
•	Describe Conversational AI workloads (≈15–20%)
3) High‑Yield Focus (Heavily Tested Patterns)
•	Service selection by scenario (Vision, Language, Speech, Document Intelligence, Search, Azure OpenAI).
•	Responsible AI principles: fairness, reliability/safety, privacy/security, inclusiveness, transparency, accountability.
•	ML task identification: regression vs. classification vs. clustering; supervised vs. unsupervised vs. reinforcement.
•	Evaluation basics: accuracy/precision/recall/F1, confusion matrix; overfitting vs. underfitting.
•	Generative AI basics in Azure OpenAI: models, prompts, content filtering, embeddings for semantic search.
4) Responsible AI – What to Recognize and Choose on the Exam
Microsoft’s six principles commonly featured in questions:
•	Fairness – avoid harmful bias; equal performance for similar cohorts.
•	Reliability & Safety – robust to errors, safe under unexpected conditions.
•	Privacy & Security – protect data via controls, encryption, access governance.
•	Inclusiveness – accessible, empowers all users.
•	Transparency – explainability; why/what a model is doing.
•	Accountability – human oversight, governance, and monitoring.
Azure ML supports these with tools like Responsible AI dashboard (fairness, error analysis) and scorecards. Know when governance/oversight is required.
5) Machine Learning Fundamentals on Azure
5.1 Concepts & Vocabulary
•	Features vs. labels; training/validation/test splits; data leakage
•	Supervised learning (regression/classification) vs. unsupervised (clustering/dimensionality reduction) vs. reinforcement
•	Overfitting vs. underfitting; regularization; cross‑validation (conceptual)
5.2 Automated ML & Azure ML Studio (no‑code focus)
1.	Connect data (Blob/Datastore), profile & prepare
2.	Select label and task type; AutoML explores algorithms/hyperparameters
3.	Train; review the leaderboard; pick best model
4.	Evaluate: confusion matrix, classification/ROC metrics; or regression metrics
5.	Deploy as web service; consume via endpoint (concept level only)
5.3 Evaluation Quick Reference
•	Classification: accuracy, precision, recall, F1, ROC/AUC
•	Regression: RMSE, MAE, R^2 (concept)
6) Computer Vision on Azure – Pick the Right Service
•	OCR / layout extraction from docs/images → Azure AI Vision OCR / Document Intelligence (for forms/tables).
•	Image classification (is this a sprinkler? yes/no, multi‑class) → Custom Vision (classification).
•	Object detection (what & where with bounding boxes) → Custom Vision (object detection).
•	General image analysis (tags, captions, brand logos, adult/racy) → Azure AI Vision Analyze.
•	Face detection/analysis → Face (concepts may still appear; know ethical restrictions).
7) Natural Language Processing (Language + Translator)
•	Sentiment analysis & opinion mining → Language service
•	Key phrase extraction → Language
•	Named entity recognition (NER) → Language
•	Summarization, PII detection/redaction → Language
•	Translation (text & documents) → Translator
8) Speech Capabilities
•	Speech to Text (dictation/transcription), custom speech
•	Text to Speech (neural voices), voice tuning
•	Speech translation
9) Document Intelligence & Azure AI Search
When to use what:
•	Document Intelligence (Form Recognizer): extract text, tables, key‑value pairs, prebuilt invoice/receipt/ID; custom models for field extraction.
•	Azure AI Search: create searchable index across files; supports vector/semantic search; can attach cognitive skills for enrichment and OCR.
10) Generative AI & Azure OpenAI – What AI‑900 Expects
•	Know what Azure OpenAI is: access to GPT family, embeddings, and image generation models with enterprise controls.
•	Basic model types and use cases: chat/completions (text), embeddings (semantic search), vision/image.
•	Safety: content filters, abuse monitoring, prompt shielding; responsible use.
•	Prompt basics: role/instructions, context/grounding, examples, constraints; iterative refinement.
11) Service-by-Scenario Drill
• Scenario: Scan invoices and capture vendor, date, totals at scale
  Answer: Document Intelligence (prebuilt invoice); for OCR only, Vision OCR
• Scenario: Detect people and forklifts with bounding boxes in warehouse images
  Answer: Custom Vision – Object Detection
• Scenario: Build multilingual chatbot that recognizes intents/entities
  Answer: Language (CLU) + Bot Framework/Azure Bot Service
• Scenario: Summarize lengthy SOP PDFs into bullets and extract key risks
  Answer: Language (summarization) or Azure OpenAI with grounding
• Scenario: Transcribe call recordings and redact PII
  Answer: Speech to Text + Language (PII)
12) Mini Labs (Conceptual, 10–20 mins each)
•	Language Studio: run sentiment and key phrase extraction on 5 sample feedback lines; compare outputs.
•	Vision: run OCR on a scanned receipt; verify layout vs. raw text.
•	Custom Vision (theory): define tags for 20 images (sprinkler/cabinet); discuss object detection vs. classification.
•	Azure ML AutoML: classify spam vs. ham CSV; review confusion matrix and F1.
•	Azure OpenAI: craft a prompt to summarize a policy into 5 safety bullets with citations placeholders.
13) Practice Questions (with Quick Answers)
Q1. Which service extracts fields from purchase orders without custom OCR code?
Answer: Document Intelligence (prebuilt/custom).
Q2. You need to identify the location of hard hats in images. Which capability?
Answer: Object Detection (Custom Vision).
Q3. You must translate English maintenance logs to Spanish at ingestion time.
Answer: Translator (document or text translation).
Q4. Model has high accuracy but misses many positives. Which metric to improve?
Answer: Recall (and F1).
Q5. Which Responsible AI principle is about making the system understandable?
Answer: Transparency.
14) Glossary (Rapid Recall)
•	Feature/Label – input variable/output target.
•	Confusion Matrix – TP/FP/TN/FN table to evaluate classifiers.
•	Precision – of predicted positives, how many are correct.
•	Recall – of actual positives, how many were found.
•	F1 – harmonic mean of precision and recall.
•	Embedding – numeric vector representation of text for semantic search.
•	Grounding – constraining an LLM to your enterprise data in context.
15) Final Week Checklist
•	I can map every common scenario to the correct Azure AI service in under 10 seconds.
•	I can explain each Responsible AI principle with an example.
•	I can choose ML task types and basic metrics confidently.
•	I know the difference between Vision OCR vs. Document Intelligence.
•	I understand what Azure OpenAI provides, where embeddings fit, and safety controls.
16) Links & Further Study
•	AI-900 Study Guide (Microsoft Learn) – skills measured and updates
•	Azure AI Fundamentals certification page (Microsoft Learn)
•	Responsible AI in Azure Machine Learning – concepts & tools
•	Introduction to AI in Azure – official learning path
•	Azure AI services documentation hub
