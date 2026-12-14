# AI Tweet Generator with Iterative Refinement using LangGraph

An AI-powered multi-agent system that generates, evaluates, and improves tweets through an iterative workflow. Built with **LangGraph**, the project orchestrates multiple Large Language Models (LLMs), where each model performs a specialized role—generation, evaluation, and optimization—to produce engaging, high-quality tweets.

## Features

* Multi-agent workflow powered by LangGraph.
* AI-generated tweets from any user-provided topic.
* Independent Generator, Evaluator, and Optimizer agents.
* Iterative refinement loop based on evaluator feedback.
* Automatic stopping when the tweet is approved or the maximum iteration limit is reached.
* Modular architecture supporting multiple LLM providers such as Gemini and Groq.
* Typed state management using LangGraph.
* Easy to extend with personalization, memory, or RAG.

## Workflow
<img width="292" height="372" alt="image" src="https://github.com/user-attachments/assets/495c552f-9e8e-41ef-9d5e-f6f3c9b43440" />

```text
User Topic 

    │
    ▼
Generate Tweet
    │
    ▼
Evaluate Tweet
    │
    ├──────────────► Approved → End
    │
    ▼
Optimize Tweet
    │
    ▼
Re-evaluate
    │
   ...
```

## Tech Stack

* Python
* LangGraph
* LangChain
* Google Gemini API
* Groq API
* Pydantic
* python-dotenv

## How It Works

1. The user provides a topic.
2. The Generator agent creates an initial tweet.
3. The Evaluator agent reviews the tweet for relevance, clarity, and engagement.
4. If improvements are required, the Optimizer agent rewrites the tweet using the evaluator's feedback.
5. The workflow repeats until the evaluator approves the tweet or the maximum iteration limit is reached.

## Future Improvements

* Personalized tweet generation based on user profile.
* Style adaptation using previous tweets.
* Structured output with JSON or Pydantic.
* Quality scoring instead of binary approval.
* RAG-based context retrieval for factual and trending content.
* Support for LinkedIn posts, blogs, and Instagram captions.
* Human-in-the-loop review and approval.

## Learning Outcomes

This project demonstrates:

* Multi-agent AI system design.
* LangGraph state management and control flow.
* Conditional routing and iterative workflows.
* Prompt engineering for specialized AI agents.
* Integration of multiple LLM providers.
* Building modular and extensible AI applications.
