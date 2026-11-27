# Day 1 – How LLMs Work and Your First API Call

**Workshop:** AI Agents Workshop – Level 1 Fundamentals  
**Platform:** Google Colab  
**Case Study:** Sweet Crumbs Home Bakery

## 1. Objective
Understand the fundamentals of Large Language Models (LLMs), learn how AI APIs work, and build a basic AI-powered customer support assistant using the Groq API.

## 2. Concepts Covered
- AI APIs and large language models
- Next-token prediction and tokens
- Temperature and response randomness
- Conversation history and memory
- Context windows
- Hallucinations and fact-based prompting
- AI engineering

## 3. Technologies Used
- Python
- Google Colab
- Groq API
- OpenAI Python SDK

## 4. API Configuration
1. Create an API key at [Groq Console](https://console.groq.com/keys).
2. Open Google Colab and select Secrets.
3. Add a secret named `GROQ_API_KEY`.
4. Enable Notebook access.

Never include the actual API key in source code or commit it to GitHub.

## 5. Implementation
### First API Call
Use the OpenAI-compatible Python SDK to connect to Groq and generate an AI response.

### Sweet Crumbs Home Bakery AI Assistant
Business facts:
- Orders require 24 hours' notice.
- All cakes have eggless versions.
- Plum Cake – ₹500.
- Chocolate Cake – ₹650.
- Cupcake – ₹80.

Assistant rules:
- Never promise a delivery time.
- If information is unavailable, respond: "I'll check with the owner."
- Keep responses friendly and under 50 words.
- Respond in English or Telugu according to the customer's language.

Use a temperature of `0.2` for more focused responses.

## 6. Experiments
| Experiment | Purpose |
| --- | --- |
| Temperature | Compare responses at 0.2 and 1.2. |
| Hallucination | Observe whether the model generates unsupported business information. |
| Memory | Explore why independent API calls do not retain conversation history. |
| Tokens | Compare token usage for English and Telugu prompts. |
| Custom business assistant | Build an assistant using business-specific facts and rules. |

## 7. How to Run
1. Open Google Colab and add the Python code from `task.py` to a notebook.
2. Configure the `GROQ_API_KEY` secret.
3. Install the dependency in a Colab code cell:

   ```python
   !pip install -q openai
   ```

4. Run the code cells and observe the responses and token usage.

## 8. Repository Structure

```text
Day-1/
├── task.py
└── README.md
```

## 9. Learning Outcomes
- Understand how LLMs generate responses.
- Connect Python applications to AI models through APIs.
- Manage API keys securely.
- Understand temperature, tokens and conversational context.
- Reduce unsupported responses through fact-based prompts.
- Build a basic AI-powered business assistant.

## 10. Conclusion
This task provides a practical introduction to LLM fundamentals, AI API integration, prompt design and the development of a basic customer support assistant.
