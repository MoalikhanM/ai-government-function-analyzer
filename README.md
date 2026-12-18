<div align="center">

# 🏛️ AI Government Function Analyzer

**An AI platform that evaluates government bodies in all aspects: whether they perform their required functions and whether their budget is justified.**

[English](README.md) · [Русский](README.ru.md)

![Status](https://img.shields.io/badge/status-production%20server-brightgreen)
![Scale](https://img.shields.io/badge/functions%20analysed-10%2C000%2B-blue)
![LLM](https://img.shields.io/badge/LLM-explainable%20ranking-8A2BE2)
![NLP](https://img.shields.io/badge/NLP-semantic%20similarity-orange)
![Python](https://img.shields.io/badge/Python-FastAPI-3776AB)

</div>

> **Note.** This is a showcase repository. The source code and the analysed data are proprietary (a government project of Kazakhstan) and are not published. Names of government bodies in the screenshots are hidden. Code walkthrough available on request.

![Analysis result](screenshots/04_analysis_result.png)

---

## 📌 Overview

Every government body has a regulation that defines its functions, goals and expected results. Checking thousands of such functions by hand is slow and inconsistent. Experts must find which functions overlap between bodies, which have no legal basis, and which do not serve any strategic goal.

The **AI Government Function Analyzer** automates this **functional analysis**. It processes lists of functions, classifies them, detects duplicated and redundant functions, verifies them against legal acts and strategic documents, and produces an analytical conclusion for each government body. The goal is to make sure every body performs the functions it was created for, and that the budget goes to functions that really matter.

The platform is being integrated into the **State Planning Information System**.

## 🎯 Comprehensive assessment of a government body

The platform does not only look for duplicates. It evaluates **a whole government body in all aspects** and answers two main questions:

1. **Does the body perform the functions it is required to?** Are its functions grounded in its regulation and legal acts? Do they belong to its own sector? Do they have clear owners in the structure? Do they serve national strategic goals?
2. **Is its budget justified?** Which functions really drive the body's goals and the Development Plan and deserve funding? Which are duplicated, redundant or without a legal basis, so their funding should be reconsidered or redistributed?

| Aspect | What is checked |
| --- | --- |
| Mandate | Whether each function matches the body's regulation and sector |
| Legal basis | Whether each function is grounded in a legal act |
| Structure | Whether every function has a responsible structural unit |
| Overlaps | Duplication inside the body and with other bodies |
| Redundancy | Functions with no unique result or strategic value |
| Strategy | Link to Key National Indicators and the Development Plan |
| Efficiency | Digitalisation potential of each function |
| Budget | Which functions justify funding, and where it can be redistributed |

The result is a **functional profile and conclusion** that decision-makers use to judge whether a body works as intended and spends its budget on the right functions.

## 🏆 Results

| Metric | Result |
| --- | --- |
| Scale | **10,000+** government functions ranked automatically, each with an AI-generated justification |
| Coverage | One methodology applied to all budget program administrators, so results are comparable across bodies |
| Analytical use | Full functional profiles and conclusions used by government bodies to prepare official analytical positions |
| Efficiency | Batch analysis of several bodies at once; significantly less time for expert review |
| Status | Backend deployed on a production server, ready for integration with the State Planning Information System |
| Presented to | The Prime Minister and the President of the Republic of Kazakhstan |

## ✨ What the platform analyses

### 1. Function ranking
Each function is automatically assigned to one of five types:

| Type | Meaning |
| --- | --- |
| Priority (sectoral) | Core functions of the body's own sector |
| Universal | Functions common to all government bodies |
| Process | Functions that support internal processes |
| Adjacent | Functions shared with or bordering other sectors |
| Auxiliary | Supporting functions |

For every function, an **LLM writes a short justification** explaining why this type was assigned, based on the function's content, purpose, expected result and role in the body's work. This makes the results transparent and much faster for experts to review.

### 2. Duplicate detection
The system finds functions that duplicate each other:
- **within one body**, between its structural units;
- **between different bodies**.

Similarity is measured by meaning, not by wording, across five criteria: **scope, action, target group, expected result and strategic goal**.

### 3. Redundancy detection
The algorithm goes beyond duplication and checks whether a function is **redundant**, considering:
- its strategic significance;
- whether it has a legal basis;
- whether its result is unique;
- whether it overlaps without justification with other powers.

This moves the analysis from "finding duplicates" to evaluating **how efficiently government powers are distributed**.

### 4. Legal verification
Each function is compared with the text of its legal act. The system finds the most relevant norm, calculates a **similarity score** and marks whether the legal basis is **confirmed or not confirmed**. The found text of the norm is shown, so the expert can check it.

### 5. Strategic alignment and digitalisation
- Mapping functions to **Key National Indicators** and the **Development Plan**.
- Assessing each function's **digitalisation potential**.
- Analysing the **organisational structure**, including functions without a clear owner.

### 6. Functional profile and conclusion
For each government body, the platform produces a **functional profile**: the number of functions, share of functions with a legal basis, share linked to the Development Plan, digitalisation potential, duplicated and redundant functions. It also drafts an **analytical conclusion with recommended management decisions**.

## 🖥️ Interface

Functions can be checked one by one or as a list. Each function is described by the government body, function name, expected result, task, legal act and article.

<p>
  <img src="screenshots/01_function_input.png" width="49%" alt="Function input">
  <img src="screenshots/02_function_list.png" width="49%" alt="Function list">
</p>

The batch mode lets experts upload **several lists of functions from different bodies at once** and run the full analysis on each in parallel: ranking, duplicates, redundancy, digitalisation, legal verification and conclusions.

![Batch processing](screenshots/03_batch_processing.png)

The result shows summary counters (functions checked, duplicates within a body, duplicates between bodies, redundant functions) and a detailed conclusion for every function.

![Analysis result](screenshots/04_analysis_result.png)

## 🏗️ How it works

```mermaid
flowchart LR
    I[Lists of functions<br/>of government bodies] --> P[Preprocessing]
    P --> R[Ranking<br/>LLM + justification]
    P --> D[Duplicate detection<br/>semantic similarity]
    P --> X[Redundancy detection]
    P --> L[Legal verification<br/>similarity to legal norm]
    P --> S[Strategic alignment<br/>& digitalisation]
    R --> F[Functional profile<br/>& conclusion]
    D --> F
    X --> F
    L --> F
    S --> F
```

1. The expert uploads lists of functions for one or several government bodies.
2. Each function is processed by independent analysis modules running in parallel.
3. **Semantic similarity** with text embeddings is used to compare functions with each other and with legal norms.
4. An **LLM** ranks functions and writes justifications and conclusions, using one fixed methodology for all bodies.
5. Results are combined into a functional profile and an analytical conclusion for decision-makers.

## 🛠️ Tech stack

| Area | Technologies |
| --- | --- |
| Backend | Python, FastAPI, batch and parallel data processing |
| AI and NLP | LLMs for classification and justifications, text embeddings, semantic similarity |
| LLM serving | vLLM on GPU servers |
| Frontend | Web interface for single and batch analysis |
| Deployment | Production server prepared for integration with the State Planning Information System |

## 👤 My role

Data Scientist / AI Engineer at **E-Finance Center**, the state IT integrator. I worked on:
- the **AI algorithms** for ranking, duplicate detection and redundancy detection;
- **LLM-based justifications** for 10,000+ functions;
- **legal verification** based on semantic similarity with legal norms;
- the **batch-analysis interface** and the **production backend**;
- preparing analytical results and **presenting** the project to the country's leadership.

## 📬 Contact

**Alikhan Oral** · Data Scientist / AI Engineer
[LinkedIn](https://www.linkedin.com/in/alikhan-oral-5923481b9/) · [GitHub](https://github.com/MoalikhanM) · oralalikhan@gmail.com

---

<sub>Source code and data are proprietary and belong to the project owner. Screenshots are shown for portfolio purposes with the names of government bodies hidden; the function shown is a sample input.</sub>
