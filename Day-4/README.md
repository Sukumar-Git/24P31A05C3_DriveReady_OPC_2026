# Day 4 – Tools, Structured Output and Google Sheets

## AI Agents Workshop – DriveReady OPC 2026

### Overview

Day 4 focuses on extending AI agents with Python tools, structured output validation and Google Sheets integration. The project enables an AI-powered bakery assistant to calculate prices, check opening hours, validate customer orders and store order information.

### Topics Covered

- **AI Agent Tools:** Connecting language models with Python functions.
- **Function Calling:** Understanding how AI models select and request tools.
- **Tool Decorators:** Creating tools using LangChain's `@tool` decorator.
- **Agent Execution:** Building agents using `create_agent`.
- **Rate Limits:** Managing API limits, retries and exceptions.
- **Pydantic:** Defining and validating structured records.
- **Google Sheets Integration:** Storing customer orders using gspread.
- **Agent Trace:** Inspecting tool calls and model responses.

### Practical Tasks

1. Configured LangChain and Groq API.
2. Created Python tools for price calculation and opening hours.
3. Implemented structured output using Pydantic.
4. Integrated Google Sheets for order storage.
5. Created an order logging tool.
6. Developed an AI agent with conversation memory.
7. Implemented API error handling.
8. Tested invalid orders and missing customer information.
9. Developed a customized stationery shop agent.
10. Analysed tool selection and agent execution traces.

### Technologies Used

- Python
- Google Colab
- Groq API
- GPT-OSS 20B
- LangChain
- Pydantic
- gspread
- Google Sheets
- CSV

### Project – Sweet Crumbs Home Bakery AI Agent

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Agent Tools

| Tool | Function |
|---|---|
| `get_price` | Calculates the total product price |
| `is_open` | Checks bakery opening hours |
| `log_order` | Validates and saves customer orders |

### Key Features

- Automatic tool selection.
- Accurate price calculation using Python.
- Customer order validation.
- Conversation memory.
- Google Sheets order storage.
- English and Telugu responses.
- API exception handling.

### Custom Business Project

A stationery shop agent was designed to calculate stationery prices, check catalogue items, extract structured customer orders and save confirmed orders into Google Sheets.

### Installation

Install the required dependencies:

```bash
pip install langchain langchain-groq gspread pydantic
```

### How to Run

1. Open the Python code in Google Colab.
2. Configure `GROQ_API_KEY` in Colab Secrets.
3. Install the required libraries.
4. Authenticate using a Google account.
5. Create or connect to the orders spreadsheet.
6. Execute the agent and test customer requests.
7. Verify saved orders in Google Sheets.

### Security

API keys are accessed using Google Colab Secrets and must not be included in the GitHub repository.

### Learning Outcomes

- Understand how AI agents interact with external tools.
- Create reusable Python tools using LangChain.
- Validate AI-generated information using Pydantic.
- Integrate AI agents with Google Sheets.
- Handle invalid customer requests and API errors.
- Analyse agent execution and tool selection.

### Conclusion

Day 4 demonstrates how AI agents can move beyond text generation by performing practical business operations. Combining LangChain, Python tools, structured output and Google Sheets provides a foundation for developing AI-powered business automation applications.

**Workshop:** DriveReady OPC 2026 – AI Agents Workshop

**Day:** 4

**Platform:** Google Colab
