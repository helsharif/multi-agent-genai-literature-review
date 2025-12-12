# Multi-Agent GenAI System for Automated Hydrology Literature Review  
**CrewAI + LLM Orchestration (GPT / Gemini)**

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/18b48ee0-31f6-4697-99c6-69ba45f2612e" />


This project demonstrates a **multi-agent GenAI system** that automates large portions of the hydrology literature review workflow. Using coordinated AI agents, the system transforms a traditionally manual, time-intensive research task into a **scalable, same-day process**, while maintaining academic structure, traceable citations, and domain specificity.

The system was designed and implemented entirely in **Python**, leveraging **CrewAI** for agent orchestration and modern large language models (OpenAI GPT and Google Gemini) for research, analysis, and scientific writing.

---

## 📌 Project Motivation

Hydrology literature reviews often require **3–7 days** of focused effort to:
- Search and filter peer-reviewed journals  
- Extract methods, datasets, and findings  
- Synthesize results across studies  
- Produce a clean, publication-ready narrative  

With the rapid growth of hydrology and water-resources research, manual synthesis has become a significant bottleneck for:
- Scientific workflows  
- Grant proposals  
- Decision-support products  

**Goal:**  
Design a multi-agent GenAI workflow that automates the repetitive components of literature review—**search, reading, analysis, and synthesis**—while preserving scientific rigor and citation transparency. :contentReference[oaicite:0]{index=0}

---

## 🧠 System Overview

The system is built around a **three-agent CrewAI pipeline**, where each agent has a clearly defined responsibility:

### 1. Research Agent — Literature Search
- Searches **peer-reviewed hydrology and water-resources journals**, including:
  - *Water Resources Research*
  - *Journal of Hydrology*
  - *Hydrology and Earth System Sciences (HESS)*
  - *Hydrological Processes*
  - *JAWRA*
- Extracts structured metadata:
  - Full citations and DOIs  
  - Study focus and methods  
  - Study region and climate context  

### 2. Analysis Agent — Deep Reading & Thematic Coding
- Performs structured reading of retrieved papers
- Extracts:
  - Objectives and data sources  
  - Models and analytical approaches  
  - Spatial and temporal scales  
  - Key findings, uncertainties, and limitations  
- Produces **cross-paper thematic groupings** suitable for synthesis

### 3. Writer Agent — Scientific Review Generator
- Generates **publication-quality literature reviews**
- Produces:
  - Structured sections (Background, Methods, Findings, Knowledge Gaps)  
  - Proper in-text citations and bibliography  
- Outputs clean **Markdown**, automatically exported to:
  - **PDF**
  - **Microsoft Word (DOCX)**  

The system intentionally uses **multiple LLMs** (GPT for research/analysis, Gemini for writing) to diversify reasoning and reduce reliance on a single model. :contentReference[oaicite:1]{index=1}

---

## ⚙️ Architecture & Workflow

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/f849a146-b434-404c-a8ff-f688d73a7334" />

## 🔁 High-Level Workflow

1. **User Topic Input**  
   A researcher provides a hydrology-focused research question or topic.

2. **CrewAI Orchestrator**  
   Manages task sequencing, context sharing, and agent coordination.

3. **Research Agent**  
   Searches peer-reviewed hydrology journals and extracts structured metadata and citations.

4. **Analysis Agent**  
   Performs deep reading, thematic coding, and cross-paper synthesis.

5. **Writer Agent**  
   Generates a publication-quality literature review with structured sections and citations.

6. **Automated Export**  
   Outputs clean Markdown, with optional PDF and DOCX generation.

