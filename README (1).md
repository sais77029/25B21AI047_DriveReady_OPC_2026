# Agentic AI – Day 2: Prompts, Memory & Python for AI Agents

### Drive Ready – AI Agents | One Person Company (OPC) 2026

**Student Name:** Gunnam Satya Sai Ram  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Learning Track:** Agentic AI  
**Technologies:** Python | Groq API | LLMs | JSON | Google Colab

---

## 1. Project Overview

This repository documents my hands-on learning and practical implementation from Day 2 of the **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey.

The primary focus of this practical is to understand how to improve interactions with Large Language Models (LLMs) through structured prompting, few-shot learning, JSON-based responses, conversation memory, and essential Python programming concepts.

As part of this implementation, I developed an AI-powered customer support chatbot for **Sweet Crumbs Home Bakery** using Python and the Groq API.

This practical demonstrates how prompt engineering, memory management, and Python programming techniques can be combined to build more structured, reliable, and context-aware AI applications.

## 2. Learning Objectives

- Understand LLM message roles: `system`, `user`, and `assistant`.
- Design structured system prompts using Role, Facts, Rules, and Format.
- Implement few-shot prompting with example conversations.
- Generate and process structured JSON responses.
- Understand conversation history and memory management.
- Work with Python dictionaries and JSON data.
- Create reusable Python functions using type hints and docstrings.
- Understand and implement Python decorators.
- Handle runtime errors using `try-except` blocks.
- Apply Python programming concepts to LLM-based applications.

## 3. Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq API |
| AI Technology | Large Language Models (LLMs) |
| Data Format | JSON |
| Programming Concepts | Functions, Dictionaries, Decorators |
| Error Handling | Try-Except Blocks |
| Core Concepts | Prompt Engineering, Few-Shot Prompting, Conversation Memory |

## 4. Project Implementation: Sweet Crumbs AI Chatbot

Developed a basic AI-powered customer support chatbot for a fictional home bakery named **Sweet Crumbs Home Bakery**.

The chatbot uses structured prompts and conversation history to provide relevant responses to customer queries.

### Key Features

- Responds to customer questions about bakery products.
- Provides product prices using a predefined menu.
- Answers questions about available eggless cake options.
- Uses system prompts to control chatbot behaviour.
- Maintains conversation history for contextual responses.
- Uses Python functions to calculate product prices.
- Handles API errors using exception handling.
- Implements decorators to log function execution.

### Sample Product Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Sample Function Execution

```text
[LOG] get_price('cupcake', 6) -> 480

Total for 6 cupcakes: ₹480
```

## 5. Python Concepts Implemented

### 5.1 Structured Prompting
Used structured system prompts to define the chatbot's role, business information, rules, and response format.

### 5.2 Few-Shot Prompting
Provided example conversations to guide the LLM in generating consistent and relevant responses.

### 5.3 JSON Handling
Explored generating and processing structured JSON outputs to make AI responses easier to understand and integrate into Python applications.

### 5.4 Conversation Memory
Implemented conversation history to help the chatbot maintain context and respond based on previous interactions.

### 5.5 Python Functions
Created reusable functions with type hints and docstrings to improve code readability and maintainability.

### 5.6 Decorators
Implemented Python decorators to log function calls and monitor execution.

### 5.7 Exception Handling
Used `try-except` blocks to handle API-related errors and prevent unexpected application failures.

## 6. How to Run the Project

**Step 1:** Clone the GitHub repository.

```bash
git clone https://github.com/razak242/24P31A0561_DriveReady_OPC_2026.git
```

**Step 2:** Open the project notebook using Google Colab.

**Step 3:** Install the required dependencies.

```python
!pip install groq openai
```

**Step 4:** Configure the Groq API key securely using environment variables or Google Colab Secrets.

**Step 5:** Execute the notebook cells sequentially.

**Step 6:** Start interacting with the Sweet Crumbs AI chatbot.

**Security Note:** Never upload API keys, passwords, or other sensitive credentials to a public GitHub repository.

## 7. Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Designing effective prompts for Large Language Models.
- Understanding different LLM message roles.
- Applying few-shot prompting techniques.
- Working with structured JSON data.
- Implementing conversation history and contextual memory.
- Developing reusable Python functions.
- Using decorators for function logging.
- Handling exceptions in API-based applications.
- Combining Python programming with LLM technologies to build AI-powered applications.

## 8. Task Completion Status

**Status: COMPLETED**

Successfully completed the Day 2 practical exercises and implemented the Sweet Crumbs AI Chatbot with structured prompting, few-shot examples, JSON handling, conversation history, Python decorators, reusable functions, and exception handling.

## 9. Learning Journey

My Agentic AI learning journey is progressing through practical implementations and real-world AI application development.

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory & Python for AI Agents.

Each practical implementation helps strengthen my understanding of Artificial Intelligence, Large Language Models, and intelligent AI application development.

---

## 👨‍💻 Author

**Gunnam Satya Sai Ram**  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Program:** B.Tech  
**Learning Journey:** Drive Ready – AI Agents | One Person Company (OPC) 2026

*Exploring AI, building intelligent applications, and learning through practical implementation.*