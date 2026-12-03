# 🍰 Agentic AI – Day 6: Workflows, Planning & LangGraph

### Sweet Crumbs Home Bakery – Intelligent Workflow System

**Learning Program:** Drive Ready – AI Agents | One Person Company (OPC) 2026  
**Student Name:** Gunnam Satya Sai Ram  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Degree:** Bachelor of Technology (B.Tech)  
**Domain:** Agentic AI | LangGraph | Workflow Automation | AI Planning

---

## 1. Project Overview

As part of Day 6 of my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey, I explored the fundamentals of AI workflows, planning techniques, state management, and conditional execution using LangGraph.

For this practical implementation, I developed **Sweet Crumbs Home Bakery – Intelligent Workflow System**, an AI-powered workflow application designed to understand customer messages, identify their intent, and automatically route requests to appropriate processing components.

The system uses Python, LangChain, LangGraph, and Groq-hosted LLMs to classify customer requests and execute different workflow branches.

Based on the detected intent, the application routes customer messages into three specialized categories:

- **FAQ:** Handles customer questions related to bakery products, delivery, pricing, operating hours, and business policies.
- **Order:** Processes cake booking requests and order-related operations.
- **Other:** Handles greetings and unrelated customer messages.

This project demonstrates how multiple AI components, specialized agents, and external tools can work together within a structured, stateful workflow.

## 2. Project Objectives

- Understand the difference between AI workflows and autonomous AI agents.
- Explore fundamental AI planning techniques.
- Implement intent classification using structured LLM outputs.
- Understand state management using LangGraph.
- Develop workflow nodes and graph connections.
- Implement conditional routing based on customer intent.
- Integrate specialized AI agents with custom Python tools.
- Visualize workflow architecture using Mermaid.
- Monitor and debug graph execution using streaming updates.
- Build structured multi-branch AI applications.

## 3. Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq API |
| AI Framework | LangChain |
| Workflow Framework | LangGraph |
| Structured Data Validation | Pydantic |
| State Management | TypedDict |
| Vector Database | ChromaDB |
| Visualization | Mermaid |
| AI Concepts | Planning, Intent Classification, Conditional Routing |
| Execution Monitoring | LangGraph Streaming |

## 4. Project Architecture

The application follows a structured workflow architecture in which customer messages are classified and routed to specialized processing nodes.

### Workflow Execution Steps

**Step 1: START – Customer Input**

The system receives a message from the customer through the conversational interface.

**Step 2: Intent Classification**

An LLM analyzes the customer message and identifies the appropriate intent using structured output.

**Step 3: Conditional Routing**

LangGraph evaluates the detected intent and selects the corresponding workflow branch.

**Step 4: Specialized Processing**

The message is forwarded to one of three processing nodes:

- FAQ Node – Retrieves relevant bakery information and generates answers.
- Order Node – Handles product pricing and order-management operations.
- Other Node – Generates predefined responses for greetings and unrelated messages.

**Step 5: END – Final Response**

The selected node generates the response and returns the result to the customer.

## 5. Workflow Architecture Diagram

The following diagram represents the execution flow of the Sweet Crumbs Intelligent Workflow System.

```text
                    START
                       |
                       v
                Customer Message
                       |
                       v
                Classify Intent
                       |
                       v
              Conditional Routing
                 /     |     \
                /      |      \
               v       v       v
              FAQ     ORDER   OTHER
               |       |       |
               v       v       v
          Search FAQ  Process  Direct
          Get Price    Order   Response
          Check Open   Get Price
               |       Log Order
                \      |      /
                 \     |     /
                       v
                      END
```

## 6. Key Concepts Implemented

### 6.1 Intent Classification

Implemented LLM-based intent classification using Pydantic structured output.

The system identifies customer messages and assigns one of three predefined intents:

- `faq`
- `order`
- `other`

This allows the workflow to understand customer requirements before executing the appropriate operations.

### 6.2 State Management Using TypedDict

Created a structured state definition named `BakeryState` using Python's `TypedDict`.

The state manages important workflow information, including:

- Customer message.
- Detected customer intent.
- Generated response.

This enables different workflow nodes to access and update shared information during graph execution.

### 6.3 LangGraph Nodes

Developed separate processing functions to represent individual workflow components.

**Implemented Nodes:**

1. Classification Node – Identifies the customer's intent.
2. FAQ Node – Processes frequently asked questions.
3. Order Node – Handles cake booking and pricing operations.
4. Other Node – Handles greetings and unrelated messages.

Each node performs a specific task within the overall workflow.

### 6.4 Conditional Edges and Routing

Implemented conditional edges in LangGraph to dynamically route customer requests based on the classification result.

The routing mechanism directs messages to the appropriate node without executing unnecessary workflow branches.

This improves workflow organization and makes the application easier to maintain and extend.

### 6.5 AI Agents and Tool Integration

Integrated specialized AI agents with custom Python tools to perform bakery-related operations.

**FAQ Agent Tools:**

| Tool | Function |
|---|---|
| `search_faq` | Retrieves relevant information from the bakery knowledge base. |
| `get_price` | Calculates bakery product prices. |
| `is_open` | Checks bakery operating hours. |

**Order Agent Tools:**

| Tool | Function |
|---|---|
| `get_price` | Calculates the total order price. |
| `log_order` | Saves customer order information. |

This implementation demonstrates how specialized agents can use external tools within a structured workflow.

### 6.6 Graph Visualization and Streaming

Explored LangGraph visualization and streaming capabilities to understand workflow execution.

**Implementation highlights:**

- Visualized graph architecture using Mermaid.
- Observed the execution of individual workflow nodes.
- Monitored conditional routing decisions.
- Used streaming updates to understand graph execution.
- Improved workflow debugging and monitoring.

## 7. Testing and Results

Performed practical testing using different customer messages to verify intent classification, conditional routing, and response generation.

### Test Cases

| Customer Message | Detected Intent | Expected Result |
|---|---|---|
| Do you deliver to my area? | FAQ | Delivery information returned. |
| Book 2 eggless plum cakes for 24 Dec. | Order | Order processing initiated and successfully saved. |
| Good morning! | Other | Greeting response returned. |
| Is the plum cake nut-free? | FAQ | FAQ agent handles the question. |

### Testing Summary

**Status:** All three workflow branches were successfully tested.

The testing process demonstrated that the application could identify different customer intents and route requests to the appropriate processing components.

## 8. How to Run the Project

**Step 1:** Open the Day 6 notebook using Google Colab.

**Step 2:** Install the required Python dependencies.

**Step 3:** Configure the Groq API key securely using Google Colab Secrets.

**Step 4:** Execute the notebook cells sequentially to initialize the environment and required components.

**Step 5:** Initialize the LangGraph state, nodes, edges, and conditional routing.

**Step 6:** Configure the FAQ and Order agents with their respective tools.

**Step 7:** Compile and execute the workflow.

**Step 8:** Test the application using different customer messages and observe the workflow execution results.

**Security Note:** Never upload API keys, authentication tokens, or other confidential credentials to a public GitHub repository.

## 9. Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Understanding the fundamentals of AI workflows and planning.
- Differentiating between traditional workflows and AI agents.
- Building stateful AI applications using LangGraph.
- Implementing structured intent classification using Pydantic.
- Managing workflow state using TypedDict.
- Creating graph nodes and conditional edges.
- Designing multi-branch workflow architectures.
- Integrating specialized AI agents with Python tools.
- Visualizing graph execution using Mermaid.
- Monitoring workflow execution through streaming updates.
- Testing and debugging multi-component AI applications.

## 10. Future Enhancements

Potential improvements for future development include:

- Implementing human approval before final order confirmation.
- Adding persistent conversation memory.
- Improving FAQ retrieval and intent classification accuracy.
- Integrating real-time order-status tracking.
- Adding customer authentication.
- Developing a user-friendly web-based chatbot interface.
- Implementing additional workflow branches for cancellations and refunds.
- Exploring advanced planning and multi-agent collaboration techniques.

## 11. Task Completion Status

**Status: COMPLETED**

Successfully developed the Sweet Crumbs Home Bakery Intelligent Workflow System using LangGraph, LangChain, Groq, and Pydantic.

The implementation demonstrates how structured intent classification, state management, conditional routing, and specialized AI agents can work together to automate customer interactions and business operations.

## 12. Learning Journey

My Agentic AI learning journey continues with a focus on building intelligent workflows, integrating specialized agents, and developing practical AI-powered automation systems.

**Previous Learning Modules:**

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory & Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant.
- **Day 4:** Building AI Agents with Tools, Structured Output & Google Sheets.
- **Day 5:** Building Agentic AI Applications with Memory & RAG.
- **Day 6:** Workflows, Planning & LangGraph.

Each practical implementation helps me strengthen my technical knowledge and develop real-world applications using Artificial Intelligence, Machine Learning, Large Language Models, and Agentic AI technologies.

---

## 👨‍💻 Author Information

**Gunnam Satya Sai Ram**  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Degree:** Bachelor of Technology (B.Tech)  
**Learning Program:** Drive Ready – AI Agents | One Person Company (OPC) 2026

*Exploring intelligent systems, designing AI workflows, and transforming innovative ideas into practical AI-powered solutions.*

---

**Project Name:** Sweet Crumbs Home Bakery – Intelligent Workflow System  
**Workshop:** Agentic AI – Day 6  
**Topic:** Workflows, Planning & LangGraph  
**Development Environment:** Google Colab  
**Task Status:** Successfully Completed