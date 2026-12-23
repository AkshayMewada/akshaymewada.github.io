---
layout: note-topic
title: Text Searches
eyebrow: Notes · Text Search
permalink: /notes/text-searches/
description: Notes on finding words, phrases, and relevant documents in text.
---
These notes explore text search from basic word matching to generating answers from retrieved information. Follow the roadmap below as I add notes for each stage.

## Learning roadmap

| Stage | Focus | What it does | Techniques | Analogy |
| :--- | :--- | :--- | :--- | :--- |
| **[1. Surface Match]({{ "/notes/text-searches/surface-match/" | relative_url }})** | **Keyword Location** | Finds whether words or phrases exist. | Tokenization, normalization, stemming/lemmatization, exact phrase search, Boolean AND/OR. | A physical index card filing system. |
| **[2. Weighted Match]({{ "/notes/text-searches/weighted-match/" | relative_url }})** | **Importance Scoring** | Ranks documents by how relevant their matching words are to the query. | TF-IDF, BM25, field weighting (title vs. body). | A librarian prioritizing the most relevant pages. |
| **[3. Robust Match]({{ "/notes/text-searches/robust-match/" | relative_url }})** | **Handling Variation** | Handles spelling errors and variations in wording, and refines matches using word proximity. | Fuzzy matching (edit distance), query expansion, proximity search. | A knowledgeable editor interpreting an imperfect query. |
| **[4. Semantic Match]({{ "/notes/text-searches/semantic-match/" | relative_url }})** | **Related Meaning** | Finds related concepts even when the query and document use different words. | Embeddings, vector representations, cosine similarity, nearest-neighbor search. | A librarian recognizing the idea behind your question. |
| **[5. Synthesis]({{ "/notes/text-searches/synthesis/" | relative_url }})** | **Grounded Answers** | Combines retrieval methods and uses retrieved material to generate an answer. | Hybrid search (keyword + vector), contextual filtering, retrieval-augmented generation (RAG). | A research assistant producing a report from sources. |

Each stage builds on the earlier ones. Dates on individual notes are references; the roadmap describes the learning progression.
