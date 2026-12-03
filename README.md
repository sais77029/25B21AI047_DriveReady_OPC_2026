# 🍰 Agentic AI – Day 4: Sweet Crumbs AI Bakery Order Assistant

### Building AI Agents with Tools, Structured Output & Google Sheets

**Learning Program:** Drive Ready – AI Agents | One Person Company (OPC) 2026  
**Student Name:** Gunnam Satya Sai Ram  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Program:** B.Tech  
**Domain:** Agentic AI | LLM Applications | Automation

---

## 1. Project Overview

As part of Day 4 of my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey, I explored how AI agents can interact with external tools, generate structured outputs, validate information, and perform automated tasks.

For this practical implementation, I developed **Sweet Crumbs – AI Bakery Order Assistant**, an intelligent conversational assistant designed to simplify customer interactions and automate bakery order management.

The application uses Python, LangChain, and the Groq API to process customer requests and execute specific operations through custom Python tools.

Additionally, I integrated Google Sheets to store validated customer orders automatically, demonstrating how AI agents can interact with external applications and manage real-world business operations.

## 2. Project Objectives

- Understand the fundamentals of tool-based AI agents.
- Develop custom Python tools using LangChain.
- Implement structured outputs using Pydantic.
- Validate customer order information before processing.
- Integrate Google Sheets with Python applications.
- Automate customer order storage.
- Understand agent tool calling and execution traces.
- Build a conversational AI assistant for business automation.

## 3. Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq API |
| AI Framework | LangChain |
| Language Model | Groq-hosted LLM |
| Data Validation | Pydantic |
| Spreadsheet Integration | Google Sheets |
| Python Library | gspread |
| AI Concepts | Tool Calling, Structured Output, Agent Execution |
| Automation | Automated Order Logging |

## 4. Project Implementation

### 4.1 AI Agent Development

Developed a conversational AI assistant capable of understanding customer requests and selecting appropriate tools to perform specific business operations.

The assistant uses LangChain to connect the LLM with custom Python functions.

### 4.2 Price Checking Tool

Implemented a custom `get_price` tool to calculate the total cost of bakery products based on the predefined menu and customer quantity.

**Features:**
- Retrieves product prices.
- Accepts product names and quantities.
- Calculates the total order price.
- Provides pricing information to customers.

### 4.3 Opening Hours Verification

Implemented an `is_open` tool to check whether the bakery is currently operating based on its predefined business hours.

This allows customers to receive relevant information about bakery availability.

### 4.4 Structured Order Validation Using Pydantic

Integrated Pydantic to define structured customer order information and validate the input before processing.

Validation includes:

- Customer order details.
- Valid bakery menu items.
- Product quantities.
- Pickup dates.
- Required information for order processing.

This approach helps maintain data consistency and reduces invalid order submissions.

### 4.5 Google Sheets Integration

Integrated Google Sheets with Python using the `gspread` library to automate customer order management.

Implemented a custom `log_order` tool to store validated and confirmed orders in a Google spreadsheet.

**Key capabilities:**
- Connects Python applications with Google Sheets.
- Stores customer order information.
- Automatically records confirmed orders.
- Maintains an organized order database.
- Reduces manual order-entry work.

### 4.6 Conversational AI and Memory

Implemented conversational interactions using a system prompt and conversation history.

The assistant can:
- Understand customer requests.
- Respond to product and pricing questions.
- Maintain conversational context.
- Use relevant tools to perform operations.
- Provide structured responses based on customer information.

## 5. Bakery Menu and Pricing

The Sweet Crumbs Home Bakery uses the following predefined product menu.

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

**Additional Information:** Eggless versions are available for all listed cake products.

## 6. Testing and Validation

Performed practical testing to verify the assistant's functionality, tool execution, and order validation.

The testing process covered:

| Test Case | Testing Objective |
|---|---|
| Price Checking | Verify product prices and total calculations. |
| Opening Hours | Check bakery operating hours. |
| Invalid Menu Items | Validate unsupported product names. |
| Missing Pickup Dates | Identify incomplete order information. |
| Invalid Quantities | Prevent invalid quantity inputs. |
| Structured Extraction | Extract customer order details from natural-language messages. |
| Google Sheets Integration | Verify that confirmed orders are recorded correctly. |

These tests helped evaluate the reliability of the assistant and ensure that customer information is validated before order storage.

## 7. How to Run the Project

**Step 1:** Open the project notebook in Google Colab.

**Step 2:** Configure your Groq API key using Google Colab Secrets.

```python
GROQ_API_KEY = userdata.get("GROQ_API_KEY")
```

**Step 3:** Execute the notebook cells sequentially.

**Step 4:** Authenticate your Google account when prompted to enable Google Sheets access.

**Step 5:** Interact with the Sweet Crumbs AI Bakery Assistant by entering customer queries.

**Step 6:** Place a sample order and verify that the validated order details are successfully stored in Google Sheets.

**Security Note:** Keep API credentials and Google authentication information secure. Never upload private credentials or secret keys to a public GitHub repository.

## 8. Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Building tool-based AI agents using LangChain.
- Creating custom Python tools using the `@tool` decorator.
- Connecting LLMs with external Python functions.
- Implementing structured data models using Pydantic.
- Validating customer information before processing.
- Integrating Google Sheets with Python using `gspread`.
- Automating customer order management.
- Understanding agent tool calls and execution traces.
- Developing practical AI-powered business automation applications.

## 9. Task Completion Status

**Status: COMPLETED**

Successfully developed the Sweet Crumbs AI Bakery Order Assistant with custom LangChain tools, Pydantic-based structured validation, conversational memory, and Google Sheets integration.

The implementation demonstrates how AI agents can use external tools and structured data to perform practical business operations.

## 10. Learning Journey

My Agentic AI learning journey continues with a focus on developing intelligent, tool-enabled applications and understanding how LLMs can automate real-world business processes.

**Previous Learning Modules:**

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory & Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant.
- **Day 4:** Building AI Agents with Tools, Structured Output & Google Sheets.

Each practical implementation helps me strengthen my knowledge of Artificial Intelligence, Machine Learning, Large Language Models, and AI agent development.

---

## 👨‍💻 Author Information

**Gunnam Satya Sai Ram**  
**Branch:** Artificial Intelligence and Machine Learning (AIML)  
**Degree:** Bachelor of Technology (B.Tech)  
**Learning Program:** Drive Ready – AI Agents | One Person Company (OPC) 2026

*Exploring Artificial Intelligence, developing intelligent agents, and transforming ideas into practical AI-powered solutions.*