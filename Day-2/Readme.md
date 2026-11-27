Day 2 – Prompts, Memory and the Python Agents Need
Workshop: AI Agents Workshop – Level 1 Fundamentals
Platform: Google Colab
Case study: Sweet Crumbs Home Bakery
Objective
Extend the Day 1 API call into a conversational chatbot using structured prompts, message history, Python functions and error handling.
Concepts covered
- System, user and assistant message roles
- Role, Facts, Rules and Format in system prompts
- Few-shot classification
- JSON extraction and json.loads()
- Conversation history and trimming
- Python dictionaries, functions, type hints and docstrings
- Decorators and specific exception handling
Implementation
The bakery menu stores plum cake (₹500), chocolate cake (₹650) and cupcake (₹80). Orders require 24 hours' notice; all cakes have eggless versions. The chatbot is instructed not to promise delivery times or invent unknown facts. It maintains recent conversation messages and handles API errors. The decorated price function calculates totals independently of the model.
Experiments
1. Compare prompts with and without the Rules section.
2. Classify five new messages using three few-shot examples.
3. Extract order details as JSON and handle invalid JSON.
4. Reduce MAX_TURNS to 2 messages and observe memory loss.
5. Use a fictional college catalogue and a custom enquiry prompt with a typed function and ten test questions.
How to run
In Google Colab, install openai using !pip install -q openai. Add GROQ_API_KEY in Secrets and enable notebook access. Upload task.py to Colab and run %run task.py. Type exit to leave the bakery chat, then enter y to run the experiments.

For local Python, install with pip install openai, configure the GROQ_API_KEY environment variable, and run python task.py.

Never commit your actual API key.
Expected checks
- Six cupcakes cost ₹480.
- Two chocolate cakes cost ₹1,300.
- Unknown business facts should trigger a fallback response.
- Shortened history can remove the customer's original name from the model's context.
Actual API outputs and compliance must be checked by running the program. Prompt instructions do not guarantee factual accuracy. The college catalogue is illustrative, not verified institutional information.
Files
Day-2/
├── task.py
└── README.md
Learning outcomes
Practice building a memory-enabled chatbot, structuring model responses, writing reusable Python functions and handling API failures. The custom catalogue and ten questions prepare for Day 3.
