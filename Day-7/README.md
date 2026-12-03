# Day 7 – Bakery Order Management with Owner Approval

## Project Overview

This project demonstrates an AI-assisted bakery order management workflow using **LangGraph**.

It manages customer orders, calculates order totals, pauses the workflow for owner approval, and saves approved orders into a CSV file.

The main goal is to ensure that an order is recorded only after the owner approves it.

## Technologies Used

- Python
- LangGraph
- Pydantic
- Google Colab
- CSV
- Pandas

## Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## Workflow

1. Customer order details are entered.
2. Pydantic validates the order details.
3. The Sales node calculates the total price.
4. The Owner Approval node pauses the workflow and requests approval.
5. The owner responds with YES or NO.
6. If approved, the Operations node saves the order in `orders.csv`.
7. If rejected, the Decline node returns an order rejection message.

## Workflow Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Sales: Validate Order and Calculate Total]
    B --> C[Owner Approval]
    C --> D{Approved?}
    D -->|Yes| E[Operations: Save Order to CSV]
    D -->|No| F[Decline Order]
    E --> G([End])
    F --> G
```

## Project Features

- Validates customer order details using Pydantic.
- Supports plum cake, chocolate cake, and cupcakes.
- Checks that the quantity is at least one.
- Calculates the total order amount.
- Uses LangGraph `interrupt()` to pause for owner approval.
- Uses `Command(resume=...)` to continue the workflow.
- Saves approved orders in a CSV file.
- Uses separate thread IDs to manage different order workflows.
- Includes tests for invalid products, invalid quantities, and rejected orders.

## Installation

Run the following command in Google Colab:

```python
!pip install -q langgraph langchain langchain-groq pydantic python-dotenv typing_extensions pandas
```

## How to Run

1. Open the project notebook in Google Colab.
2. Run the installation and import cells.
3. Define the bakery menu and order validation model.
4. Define the LangGraph workflow nodes.
5. Build and compile the graph with a checkpointer.
6. Enter the customer order details.
7. Run the order workflow.
8. Review the owner approval request.
9. Enter `yes` to approve or `no` to reject.
10. Check the generated `orders.csv` file.

## Owner Approval

The project uses LangGraph's `interrupt()` function to pause execution until the owner provides a decision.

To continue the workflow, it uses:

```python
Command(resume=owner_response)
```

If the owner approves the order, it proceeds to the Operations node. Otherwise, it proceeds to the Decline node.

## Output File

The project generates:

**`orders.csv`**

This file stores approved bakery orders, including customer details, product, quantity, order date, eggless preference, and total amount.

## Testing

The notebook includes tests for:

- Valid customer orders.
- Invalid product names.
- Invalid quantities.
- Owner approval (YES).
- Owner rejection (NO).
- CSV order storage.

## Project Structure

```text
Day7_Bakery_Order_Approval/
│
├── Day7_Bakery_Order_Approval.ipynb
├── README.md
├── requirements.txt
└── orders.csv
```

## Learning Outcomes

After completing this project, I learned:

- How to build workflows using LangGraph.
- How to create and connect workflow nodes.
- How to validate data using Pydantic.
- How to use conditional edges for decision-making.
- How to pause and resume workflows using `interrupt()` and `Command`.
- How to implement an owner approval process.
- How to save approved orders into CSV files.

## Conclusion

This project demonstrates how LangGraph can be used to build a structured bakery order management system with human-in-the-loop approval.

The workflow ensures that only owner-approved orders are saved, making the order process more controlled and organized.
