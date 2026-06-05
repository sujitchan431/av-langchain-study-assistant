# 6th Assignment — LangChain Agentic AI (Study Assistant Quiz Generator)

## Project Overview

LangChain pipeline that reads a PDF study document, summarizes it into key bullet points, then generates 5 multiple-choice quiz questions — all chained automatically. Built as a **Study Assistant** using `SequentialChain`.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| LLM Orchestration | LangChain (LLMChain, SequentialChain, PromptTemplate) |
| LLM | OpenAI GPT-3.5-turbo via `langchain-openai` |
| PDF Parsing | PyPDF2 |
| Format | Jupyter Notebook |

## File Structure

```
6th langchain agentic AI/
├── study_assistant_quiz_generator.ipynb  ← Main LangChain notebook
├── PukOZpvRByjDxhJWCvbO_Prompt Engineering (1).pdf  ← Input study material
└── study_assistant_quiz_generator.zip   ← Submitted copy
```

## Pipeline Architecture

```
PDF File → PyPDF2 (text extract, truncate to 4000 chars)
    → SummaryChain (LLMChain + PromptTemplate)  → 5-8 bullet summary
    → QuizChain (LLMChain + PromptTemplate)     → 5 MCQ questions (a/b/c/d + answer)
    
Orchestration: SequentialChain (summary_chain → quiz_chain)
```

## Chain Design

### Chain 1 — Summarization
- **Input:** raw study material text
- **Prompt role:** expert educator
- **Output:** 5-8 bullet points covering key concepts

### Chain 2 — Quiz Generation
- **Input:** summary from Chain 1
- **Prompt role:** expert quiz creator
- **Output:** 5 MCQs with 4 options each, correct answer marked
- **Requirements enforced:** plausible distractors, different concepts per question

## Features

- **Context truncation:** PDF text capped at 4,000 chars to avoid LLM token overflow
- **Interactive mode:** accepts custom text input for testing outside the PDF
- **Verbose mode:** `SequentialChain(verbose=True)` shows chain execution trace
- **Expected output documented:** example summary + 2 sample questions in notebook

## Use Case

- Topic: Prompt Engineering (loaded from provided PDF)
- Tests: Zero-shot, Few-shot, Chain-of-Thought, agent context, prompt elements

## Work Completed

- [x] PDF loading and preprocessing with PyPDF2
- [x] Two-stage SequentialChain pipeline
- [x] Custom PromptTemplates for summarization and quiz roles
- [x] Interactive custom-text testing cell
- [x] Expected output example documented in notebook

## Complexity

**Low-Medium** — First LangChain project. Core concept: chain composition via SequentialChain. No vector DB, no agents, no tools — pure LLM chain orchestration.
