# 🍰 Agentic AI – Day 5: Sweet Crumbs AI Assistant with Memory & RAG

### Building Intelligent AI Agents Using Retrieval-Augmented Generation and Conversational Memory

**Learning Program:** Drive Ready – AI Agents | One Person Company (OPC) 2026  
**Student Name:** Gunnam Satya Sai Ram  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Degree:** B.Tech  
**Domain:** Agentic AI | RAG | Vector Databases | Memory Management

---

## 1. Project Overview

As part of Day 5 of my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey, I explored Retrieval-Augmented Generation (RAG), vector databases, semantic search, and conversational memory.

For this practical implementation, I developed **Sweet Crumbs – Agentic AI with Memory & RAG**, an intelligent bakery assistant designed to provide accurate and context-aware responses to customer queries.

The application uses Python, LangChain, LangGraph, Groq, and ChromaDB to retrieve relevant business information and generate responses based on stored knowledge.

By integrating a vector database with conversational memory, the assistant can retrieve relevant bakery policies, maintain conversation context, and reduce incorrect or unsupported responses.

This project demonstrates how Retrieval-Augmented Generation and memory management can improve the reliability and effectiveness of AI-powered customer support applications.

## 2. Project Objectives

- Understand the fundamentals of Retrieval-Augmented Generation (RAG).
- Explore vector databases and their applications in AI.
- Store bakery business information in ChromaDB.
- Implement semantic search for relevant information retrieval.
- Integrate custom retrieval tools into an AI agent.
- Implement conversational memory using LangGraph.
- Maintain independent conversation histories using thread IDs.
- Improve response accuracy by grounding answers in retrieved information.
- Reduce hallucinations in LLM-powered applications.

## 3. Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq API |
| AI Framework | LangChain |
| Agent Framework | LangGraph |
| Vector Database | ChromaDB |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Search Technique | Semantic Search |
| Memory Management | Checkpoint-Based Memory |
| Core Concepts | Embeddings, Retrieval, Context Management |

## 4. Project Implementation

### 4.1 ChromaDB Knowledge Base Development

Created a ChromaDB collection named `sweet_crumbs_faq` to store 12 predefined bakery-related facts.

The knowledge base acts as an information source for answering customer questions.

**Information Categories:**

- Delivery policies and delivery charges.
- Accepted payment methods.
- Order cancellation policies.
- Photo cake requirements.
- Advance order notice periods.
- Eggless cake availability.
- Allergen information.
- Cake storage instructions.
- Custom cake messages.
- Candle availability.
- Discount policies.
- Customer pickup timings.

### 4.2 Semantic Search Implementation

Implemented vector-based semantic search to identify relevant information from the ChromaDB knowledge base based on customer questions.

Unlike traditional keyword matching, semantic search focuses on understanding the meaning and context of a query.

**Example Interaction:**

**Customer Query:**

"What is your delivery policy and delivery charge?"

**Retrieved Information:**

"We deliver within 5 km of the bakery. Delivery is Rs 50, free for orders above Rs 1,000."

This approach helps the assistant retrieve relevant business information even when customers use different words to ask similar questions.

### 4.3 Custom FAQ Search Tool

Developed a custom Python tool named `search_faq` to connect the AI agent with the ChromaDB knowledge base.

**Key Features:**

- Accepts customer questions as input.
- Performs semantic search in ChromaDB.
- Retrieves relevant bakery information.
- Provides retrieved content to the AI agent.
- Supports accurate responses to business policy questions.

This implementation demonstrates how external knowledge retrieval can be integrated into an AI agent through custom tools.

### 4.4 Conversational Memory Using LangGraph

Implemented checkpoint-based conversational memory to maintain context across multiple customer interactions.

The implementation uses LangGraph memory capabilities to preserve conversation history.

**Key Features:**

- Maintains previous conversation messages.
- Supports contextual follow-up questions.
- Uses separate thread IDs for different customers.
- Keeps individual customer conversations independent.
- Improves continuity during multi-turn conversations.

### 4.5 Reliable Response Generation

Configured the AI assistant to use retrieved knowledge when answering bakery-related policy questions.

The assistant follows instructions to:

- Prioritize information retrieved from the knowledge base.
- Avoid inventing unsupported business policies.
- Communicate clearly when information is unavailable.
- Provide relevant answers based on customer queries.
- Maintain conversational context during interactions.

This approach helps reduce hallucinations and improves the reliability of the assistant.

## 5. Testing and Validation

Performed practical testing to evaluate knowledge retrieval, response accuracy, and conversational memory.

| Test Case | Testing Objective |
|---|---|
| Delivery Policy | Verify retrieval of delivery information and charges. |
| Allergen Information | Retrieve relevant allergen details. |
| Photo Cake Notice Period | Check advance booking requirements. |
| UPI Payment | Verify accepted payment methods. |
| Unknown Questions | Check assistant behaviour when information is unavailable. |
| Conversation Context | Test contextual follow-up questions. |
| Customer Isolation | Verify independent conversations using separate thread IDs. |

These tests helped evaluate the assistant's ability to retrieve relevant information and maintain consistent responses across multiple interactions.

## 6. How to Run the Project

**Step 1:** Open the Day 5 project notebook using Google Colab.

**Step 2:** Install the required Python dependencies.

**Step 3:** Configure the Groq API key securely using Google Colab Secrets.

**Step 4:** Execute the required setup and agent-tool implementation cells.

**Step 5:** Create the ChromaDB FAQ collection and populate it with bakery information.

**Step 6:** Configure the custom `search_faq` retrieval tool.

**Step 7:** Initialize the AI agent with conversational memory and checkpointing.

**Step 8:** Run customer queries and perform retrieval and conversation-memory tests.

**Security Note:** Never expose API keys, authentication tokens, or private credentials in public GitHub repositories.

## 7. Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Understanding Retrieval-Augmented Generation (RAG) architecture.
- Working with vector databases using ChromaDB.
- Understanding semantic search and information retrieval.
- Creating and managing knowledge bases.
- Integrating custom retrieval tools into AI agents.
- Implementing conversational memory using LangGraph.
- Understanding checkpoint-based memory management.
- Managing independent conversations using thread IDs.
- Grounding LLM responses in retrieved business information.
- Developing more reliable and context-aware AI assistants.

## 8. Task Completion Status

**Status: COMPLETED**

Successfully implemented the Sweet Crumbs AI Bakery Assistant using Retrieval-Augmented Generation, ChromaDB, LangChain, and LangGraph.

The implementation demonstrates how vector-based knowledge retrieval and conversational memory can work together to build intelligent, context-aware, and more reliable AI-powered applications.

## 9. Future Enhancements

Potential improvements for future development include:

- Expanding the bakery knowledge base with additional business information.
- Improving semantic retrieval accuracy.
- Implementing advanced RAG techniques.
- Developing a web-based chatbot interface.
- Integrating real-time order tracking.
- Adding customer-specific order history.
- Exploring more advanced AI agent architectures.
- Integrating additional external tools and APIs.

## 10. Learning Journey

My Agentic AI learning journey continues with a focus on developing intelligent applications using LLMs, external tools, knowledge retrieval, and memory management.

**Previous Learning Modules:**

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory & Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant.
- **Day 4:** Building AI Agents with Tools, Structured Output & Google Sheets.
- **Day 5:** Building Agentic AI Applications with Memory & RAG.

Each practical implementation helps me strengthen my technical knowledge and develop real-world applications using Artificial Intelligence, Machine Learning, and Agentic AI technologies.

---

## 👨‍💻 Author Information

**Gunnam Satya Sai Ram**  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Degree:** Bachelor of Technology (B.Tech)  
**Learning Program:** Drive Ready – AI Agents | One Person Company (OPC) 2026

*Learning continuously, exploring intelligent technologies, and building practical AI-powered solutions.*

---
**Project:** Sweet Crumbs – Agentic AI with Memory & RAG  
**Day:** 05  
**Status:** Successfully Completed