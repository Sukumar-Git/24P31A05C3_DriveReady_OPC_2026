# Day 3 – Introduction to AI Agents and LangChain

## AI Agents Workshop – DriveReady OPC 2026

### Overview

Day 3 focuses on understanding AI agents and building AI-powered assistants using the LangChain framework. The practical task involves developing a Sweet Crumbs Home Bakery assistant with conversation memory, prompt templates, automated testing and basic agent implementation.

### Topics Covered

- **Chatbots vs AI Agents:** Understanding the differences between conversational assistants and action-oriented agents.
- **Components of AI Agents:** Understanding the brain, instructions, tools and memory.
- **Agent Loop:** Understanding the Think, Act, Observe and Repeat process.
- **LangChain:** Using a framework to develop LLM-powered applications.
- **Prompt Templates:** Creating reusable and structured prompts.
- **Chains:** Connecting prompts, language models and output parsers.
- **Conversation Memory:** Maintaining customer information across interactions.
- **Automated Testing:** Evaluating AI responses using CSV-based test cases.
- **Temperature:** Observing variations in AI-generated responses.

### Practical Tasks

1. Install and configure LangChain and the Groq API.
2. Create a system prompt for Sweet Crumbs Home Bakery.
3. Build an assistant using LangChain chains.
4. Implement conversation memory.
5. Create a `tests.csv` file containing customer questions and expected keywords.
6. Evaluate assistant responses using automated tests.
7. Create a basic LangChain agent.
8. Experiment with different temperature settings.
9. Develop a customized stationery shop assistant.

### Technologies Used

- Python
- Google Colab
- Groq API
- LangChain
- LangChain Groq
- GPT-OSS 20B
- CSV

### Project – Sweet Crumbs Home Bakery Assistant

The assistant is designed to answer customer questions about bakery products, prices, eggless options and order requirements.

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Key Features

- Customer enquiry handling.
- Conversation history and memory.
- English and Telugu responses.
- Business-specific system instructions.
- Automated response testing.
- Handling unknown information without inventing business details.

### Installation

Install the required libraries:

```bash
pip install langchain langchain-groq
```

Configure the `GROQ_API_KEY` using Google Colab Secrets before executing the program.

### Learning Outcomes

- Understand the fundamentals of AI agents.
- Build AI assistants using LangChain.
- Create reusable prompt templates and chains.
- Implement conversation memory.
- Evaluate AI-generated responses using test cases.
- Understand how temperature affects response consistency.
- Develop customized business assistants.

### Conclusion

Day 3 provides practical experience in developing AI-powered assistants using LangChain. It demonstrates how language models, prompts, memory and automated testing can be combined to create structured AI applications and introduces the foundations of agentic AI.

**Workshop:** DriveReady OPC 2026 – AI Agents Workshop  
**Day:** 3  
**Platform:** Google Colab
