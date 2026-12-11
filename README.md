# Cognitive Offloading in Study: Manual Notes vs. AI Summaries

## Overview

This project investigates the effects of AI-generated summaries on students' learning, comprehension, and information retention compared to traditional handwritten note-taking.

As AI tools become increasingly integrated into educational environments, they offer students new ways to process and organize information. However, it remains important to understand whether relying on AI-generated summaries leads to the same level of knowledge retention as actively processing information through manual note-taking.

The study compares two learning approaches through a small experimental study involving 16 participants, divided into two groups.

## Research Objective

The main objective is to investigate whether using AI-generated summaries instead of handwritten notes affects:

- Information retention and free recall.
- Comprehension of the original material.
- Depth of elaboration in written responses.
- Semantic and lexical similarity between participants' summaries and the source material.
- Retention of key concepts and specific details.

## Experimental Design

A total of 16 participants were divided into two groups (8 participants each).

| Group | Study Method |
|---|---|
| Manual Group | Read the original article and took handwritten notes using their preferred method. |
| AI Group | Read the original article and an AI-generated summary instead of taking notes. |

Both groups had a maximum of 15 minutes for the study phase and subsequently completed the same assessment.

### Source Material

The experiment used an IELTS Academic Reading passage titled *"Catching Water from the Clouds"*, focusing on fog harvesting technology and its social, economic, and environmental implications.

The AI-generated summary was produced using a single prompt, without additional instructions or subsequent refinements.

The experiment was conducted through **Qualtrics**, which was used to present the materials and collect participants' responses.

### Assessment

The test consisted of five questions:

- **Q1 – Multiple Choice:** Factual comprehension.
- **Q2 – Short Answer:** Identification of project difficulties.
- **Q3 – Short Answer:** Social and economic impact.
- **Q4 – Short Answer:** Long-term sustainability.
- **Q5 – Open Response:** An independent 3–5-line summary written within 3 minutes.

## Methodology

The project combines descriptive and correlational analyses with Natural Language Processing techniques.

### 1. NLP Analysis

The participants' responses to Q5 were analyzed using three complementary approaches.

**Semantic Similarity**

- Model: Sentence-BERT (`all-MiniLM-L6-v2`).
- Sentence embeddings were generated for participants' summaries, the original article, and the AI-generated summary.
- Cosine similarity was used to measure semantic resemblance.

**Lexical Similarity**

- Technique: TF-IDF (Term Frequency-Inverse Document Frequency).
- Cosine similarity was used to evaluate vocabulary overlap between participants' responses and the reference texts.

**Concept Coverage**

- Fourteen key concepts were identified from the original article.
- Regular expressions and keyword matching were used to detect their presence in participants' responses.
- Manual corrections were applied where necessary.

**Omitted Information Analysis**

An additional analysis investigated whether participants retained specific information from the original article that had been omitted or simplified in the AI-generated summary.

Six selected details were examined to compare the information independently recalled by the two groups.

### 2. Descriptive and Correlational Analysis

Additional analyses examined:

- Word count of participants' Q5 responses.
- Information retention scores.
- Elaboration scores.
- Performance on comprehension questions.
- Correlations between retention and elaboration.

Pearson's correlation coefficient and Spearman's rank correlation coefficient were used to investigate the relationship between retention and elaboration.

### 3. Psychological Framework

The results were interpreted in relation to four psychological concepts:

- **Levels of Processing** (Craik & Lockhart).
- **Cognitive Offloading**.
- **Google Effect**.
- **Illusion of Competence**.

## Key Findings

### Written Recall and Comprehension

The Manual group achieved higher average scores in written recall and elaboration.

| Metric | Manual | AI |
|---|---:|---:|
| Average Q5 word count | 141.38 | 56.50 |
| Retention (out of 36) | 17.38 | 9.38 |
| Elaboration (out of 8) | 6.75 | 5.25 |
| Q2–Q4 (out of 6) | 5.88 | 5.38 |

### NLP Results

**Semantic Similarity**

The Manual group obtained higher semantic similarity scores with both reference texts:

| Reference | Manual | AI |
|---|---:|---:|
| Original article | 0.759 | 0.694 |
| AI-generated summary | 0.821 | 0.713 |

The comparison with the AI-generated summary is used as a common reference point. Importantly, the Manual group was never exposed to this summary.

**Lexical Similarity**

| Reference | Manual | AI |
|---|---:|---:|
| Original article | 0.084 | 0.049 |
| AI-generated summary | 0.109 | 0.072 |

**Concept Coverage**

The Manual group demonstrated higher coverage in 10 out of the 14 identified concepts.

Frequently recalled concepts included external funding, mesh technology, fog harvesting, women saving time, and seasonal fog and wells.

**Omitted Information**

The Manual group recalled five instances across the six selected details, while none of these details were identified in the AI group's answers.

### Retention and Elaboration Correlation

A positive association was observed between information retention and elaboration:

| Group | Pearson's r | Spearman's ρ |
|---|---:|---:|
| All participants | 0.764 | 0.826 |
| Manual | 0.698 | 0.898 |
| AI | 0.835 | 0.813 |

These results indicate that participants who recalled more information also tended to provide more elaborated responses.

## Conclusion

The findings suggest that traditional handwritten note-taking was associated with better written recall, higher elaboration, and broader concept coverage compared to the use of AI-generated summaries.

However, the difference between the groups was smaller in the targeted comprehension questions.

The results should be interpreted as preliminary evidence rather than definitive conclusions, considering the small sample size (N = 16) and the difference in response length between the groups.

## Limitations

- Small sample size: only 16 participants.
- Differences in written response length between groups.
- Limited experimental scope and a single reading passage.
- Semantic similarity does not directly measure memory accuracy.
- Concept coverage identifies whether information was mentioned, not how accurately or thoroughly it was explained.
- The study does not establish a causal relationship between study method and learning outcomes.

## Technologies and Tools

- **Python** – Data processing and NLP analysis.
- **Sentence-BERT** – Semantic embeddings.
- **TF-IDF** – Lexical similarity.
- **Cosine Similarity** – Text similarity measurement.
- **Regular Expressions** – Concept detection.
- **Qualtrics** – Experimental design and data collection.

## Authors

**Davide Giardini**  
**Indira Nukeshova**

University of Padua – Department of Mathematics  
Course: Cognitive, Behavioral and Social Data (PS0000017)  
Academic Year: 2026/2027
