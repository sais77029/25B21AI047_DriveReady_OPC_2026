# Agentic AI – Day 3: Building an AI Customer Support Assistant

### Sweet Crumbs Home Bakery | Drive Ready – AI Agents | OPC 2026

**Student Name:** Gunnam Satya Sai Ram  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Program:** B.Tech  
**Technologies:** Python | LangChain | Groq API | GPT-OSS-120B | Google Colab

---

## 1. Project Overview

As part of Day 3 of my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey, I explored the practical implementation of Large Language Models (LLMs), prompt engineering, automated testing, and fundamental AI agent concepts.

The main objective of this practical was to understand how to build, configure, evaluate, and improve an intelligent customer support application using Python, LangChain, and the Groq API.

For this implementation, I continued developing the **Sweet Crumbs Home Bakery AI Assistant**, a customer support chatbot designed to handle customer queries related to bakery products, pricing, and business policies.

This project demonstrates how structured system prompts, LLM chains, conversation history, and automated evaluation techniques can be combined to develop more reliable and consistent AI-powered applications.

## 2. Learning Objectives

- Understand the fundamentals of LLM-powered applications.
- Develop structured system prompts using prompt engineering techniques.
- Build LLM chains using the LangChain framework.
- Integrate Groq-hosted language models with Python.
- Implement conversation history for contextual interactions.
- Perform automated testing of chatbot responses.
- Evaluate LLM performance using test pass rates.
- Experiment with prompt improvements and temperature settings.
- Understand the differences between traditional Python programs, LLM applications, and AI agents.
- Develop reusable Python functions for future agent-tool integration.

## 3. Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM Framework | LangChain |
| LLM API Provider | Groq API |
| Language Model | GPT-OSS-120B |
| Prompt Engineering | System Prompt, ChatPromptTemplate |
| Testing | CSV-Based Automated Testing |
| Data Handling | Python, CSV |
| Core Concepts | LLM Chains, Conversation History, AI Agents |

## 4. Project Implementation

### 4.1 System Prompt Engineering

Designed a custom SYSTEM prompt to define the chatbot's identity, responsibilities, business information, and behavioural guidelines.

Implementation highlights:

- Defined the chatbot's role and responsibilities.
- Incorporated five predefined business facts.
- Established three behavioural rules.
- Added instructions to prevent incorrect product pricing.
- Restricted the chatbot from making unconfirmed business promises.
- Improved response consistency and relevance.

### 4.2 LLM Chain Development

Developed an LLM processing pipeline using LangChain and integrated it with the Groq API.

Key implementation features:

- Used `ChatPromptTemplate` to structure conversations.
- Integrated the GPT-OSS-120B model through Groq.
- Configured the chatbot to generate responses based on system instructions.
- Implemented conversation history to maintain contextual interactions.

### 4.3 Automated Testing

Developed an automated testing mechanism to evaluate the chatbot's response quality.

Implementation details:

- Created a `tests.csv` file containing 10 customer questions.
- Defined expected response keywords for each test case.
- Developed a Python testing function to evaluate generated responses.
- Compared actual responses against expected keywords.
- Calculated overall performance using test pass rates.

This approach helped evaluate chatbot behaviour systematically instead of relying only on manual testing.

### 4.4 Prompt Improvement Experiment

Conducted a prompt improvement experiment to understand how system instructions influence LLM performance.

Experiment process:

1. Executed the initial chatbot implementation.
2. Recorded the baseline automated testing results.
3. Improved the SYSTEM prompt by introducing a price-calculation instruction.
4. Executed the automated tests again.
5. Compared the baseline and improved prompt results.

This experiment demonstrated the importance of clear and specific instructions in improving LLM responses.

### 4.5 Temperature Experiment

Experimented with different LLM generation settings to understand their influence on response behaviour.

The model was tested twice using a temperature setting of `1.0`.

**Experimental Results**

| Experiment | Temperature | Pass Rate |
|---|---:|---:|
| Run 1 | 1.0 | 60% |
| Run 2 | 1.0 | 60% |

**Observation:**

Both experimental runs achieved an identical pass rate of 60%.

This indicates that repeated executions with the same temperature setting can produce the same overall evaluation score. However, temperature alone does not guarantee identical responses or performance.

### 4.6 Understanding AI Agents

Explored the fundamental differences between traditional Python programming, standalone LLM interactions, and AI agents.

| Concept | Description |
|---|---|
| Plain Python Code | Executes predefined instructions and functions. |
| Single LLM Call | Generates responses based on user input and prompts. |
| AI Agent | Uses an LLM to determine actions and interact with tools to accomplish tasks. |

Additionally, implemented two reusable Python functions as preparation for future agent-tool integration.

**Function 1: `get_price()`**

Calculates bakery product prices based on the selected product and required quantity.

**Function 2: `check_order_availability()`**

Checks whether a customer's order follows the bakery's minimum 24-hour advance-order policy.

These functions establish the foundation for integrating external tools into future AI agent applications.

## 5. Repository Structure

```text
agenticAI-Day3/
│
├── agenticAI_Day3.ipynb
├── tests.csv
└── README.md
```

| File Name | Description |
|---|---|
| `agenticAI_Day3.ipynb` | Google Colab notebook containing the complete implementation and experiments. |
| `tests.csv` | Dataset containing customer questions and expected response keywords. |
| `README.md` | Project documentation describing the implementation and learning outcomes. |

## 6. Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Designing structured SYSTEM prompts for business-specific AI applications.
- Building LLM chains using LangChain.
- Integrating GPT-OSS-120B through the Groq API.
- Managing conversation history for contextual responses.
- Developing automated evaluation systems for chatbot testing.
- Measuring chatbot performance using test pass rates.
- Understanding the impact of prompt modifications on LLM responses.
- Experimenting with temperature settings.
- Understanding the fundamental architecture of AI agents.
- Creating reusable Python functions for future tool integration.

## 7. Task Completion Status

**Status: COMPLETED**

Successfully implemented and tested the Day 3 practical exercises, including system prompt engineering, LangChain integration, conversation history, automated chatbot evaluation, prompt improvement experiments, temperature testing, and reusable Python functions.

## 8. Learning Journey

My Agentic AI learning journey continues with a focus on developing intelligent applications through practical implementation.

**Previous Learning Modules:**

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory & Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant.

Each day provides an opportunity to strengthen my technical knowledge, explore emerging AI technologies, and develop practical skills in building intelligent AI-powered applications.

---

## 9. Author Information

**Gunnam Satya Sai Ram**  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Degree:** Bachelor of Technology (B.Tech)  
**Learning Program:** Drive Ready – AI Agents | One Person Company (OPC) 2026

*Learning, experimenting, and building intelligent AI solutions through continuous practical development.*