# Context Engineering Demo with AutoGen

A comprehensive demonstration of context engineering techniques using Microsoft's AutoGen framework and OpenAI LLMs.

## What is Context Engineering?

Context engineering is the practice of managing and optimizing the context (conversation history and information) sent to Large Language Models (LLMs) to improve performance, reduce costs, and work within token limits.

## Demo Concepts

This project demonstrates four key context engineering techniques:

### 1. **WRITE** - Context Creation and Token Tracking
- Shows how context grows with each message
- Visualizes token consumption
- Demonstrates context window limitations

### 2. **SELECT** - Selective Context Passing
- Filters relevant messages from conversation history
- Reduces unnecessary context
- Improves response quality and reduces costs

### 3. **COMPRESS** - Context Compression
- Summarizes long conversations
- Maintains key information while reducing tokens
- Extends effective conversation length

### 4. **ISOLATE** - Context Isolation
- Separates different conversation contexts
- Prevents context leakage between tasks
- Manages multiple independent conversations

## Project Structure

```
Context Engineering/
├── README.md
├── requirements.txt
├── config.json (create from config.example.json)
├── demos/
│   ├── 1_context_write.py      # Basic context and token tracking
│   ├── 2_context_select.py     # Selective message passing
│   ├── 3_context_compress.py   # Context summarization
│   └── 4_context_isolate.py    # Context isolation
├── utils/
│   ├── __init__.py
│   ├── token_counter.py        # Token counting utilities
│   └── visualizer.py           # Visual output helpers
└── main_demo.py                # Run all demos with visual comparison

```

## Setup Instructions

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure OpenAI API Key

Create a `config.json` file from the template:

```bash
cp config.example.json config.json
```

Edit `config.json` and add your OpenAI API key:

```json
{
  "api_key": "your-openai-api-key-here",
  "model": "gpt-3.5-turbo",
  "max_tokens": 4096
}
```

### 3. Run Individual Demos

```bash
# Demo 1: Context Write
python demos/1_context_write.py

# Demo 2: Context Select
python demos/2_context_select.py

# Demo 3: Context Compress
python demos/3_context_compress.py

# Demo 4: Context Isolate
python demos/4_context_isolate.py
```

### 4. Run Complete Demo Suite

```bash
python main_demo.py
```

## Key Learnings

- **Token Management**: Understanding how context grows and impacts costs
- **Strategic Selection**: Choosing what context to include
- **Compression Techniques**: Maintaining information density
- **Context Boundaries**: Preventing information leakage

## Requirements

- Python 3.8+
- OpenAI API key
- AutoGen framework
- tiktoken for token counting

## Visual Output

Each demo provides:
- Token usage visualization with bars
- Context size comparisons
- Before/After examples
- Real-time metrics

## Cost Considerations

The demos use GPT-3.5-turbo by default to minimize costs. You can change to GPT-4 in `config.json` for better results (higher cost).

Estimated cost per full demo run: $0.05 - $0.20 depending on model choice.

## License

MIT License - Feel free to use for learning and demonstrations.



# Context Engineering

A simple Python project to explore **Context Engineering** concepts in Generative AI applications.

## Overview

This project demonstrates how better context leads to better Large Language Model (LLM) responses.  
Instead of only focusing on prompt wording, this project highlights the importance of providing the model with the **right supporting information**, such as:

- system instructions
- user query
- retrieved content
- chat history
- constraints
- examples
- task-specific context

## What is Context Engineering?

**Context Engineering** is the practice of designing and providing the right context to an LLM so it can generate more accurate, relevant, and reliable responses.

It goes beyond prompt engineering.

### Prompt Engineering
Prompt engineering focuses on **how you ask** the model.

### Context Engineering
Context engineering focuses on **what the model knows while answering**.

## Why Context Engineering Matters

Without proper context, LLMs may:

- give generic answers
- miss important details
- hallucinate facts
- ignore user intent
- produce inconsistent outputs

With proper context, LLMs can:

- generate more relevant answers
- reduce hallucinations
- handle multi-step tasks better
- respond in a more structured way
- perform better in business use cases

## Real-World Use Cases

This concept is useful in:

- document question answering
- RAG applications
- AI copilots
- enterprise assistants
- SAP/business workflow support
- customer service bots
- email drafting tools
- field mapping and comparison tools

## Project Goals

The goals of this project are to:

- understand the difference between prompt engineering and context engineering
- demonstrate the role of context in LLM outputs
- build a simple foundation for more advanced GenAI workflows
- explore how context improves response quality in practical scenarios

## Example

### Without Proper Context
User asks:

> Why is this field not mapped?

The model may return a generic answer.

### With Proper Context
If the model is given:

- source fields
- target template
- mapping rules
- sample values
- migration requirements

then the answer becomes much more accurate and useful.

## Project Structure

```bash
ContextEngineering/
│── main.py
│── requirements.txt
│── README.md
│── pyproject.toml
│── .env



# Context Engineering

A beginner-friendly Generative AI project focused on understanding **Context Engineering** and how it improves Large Language Model (LLM) responses in real-world applications.

---

## Project Description

This project explores the idea that getting better LLM results is not only about writing a better prompt, but also about giving the model the **right context**.

In many AI applications, prompt engineering alone is not enough. The model performs much better when it receives useful supporting information such as:

- user intent
- task instructions
- retrieved documents
- previous conversation
- examples
- constraints
- expected output format

This overall design is called **Context Engineering**.

---

## Prompt Engineering vs Context Engineering

### Prompt Engineering
Prompt engineering is about **how you ask** the model.

Example:
```text
Act as a migration expert and explain the mismatch in simple terms.
