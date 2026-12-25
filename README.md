# Marhaba Cattle Dairy: Multi-Agent Team

A practice mini-project showing how AI agents work together, using a **fictional** dairy dataset. It is built with LangChain and LangGraph.

## How it works

It uses the **supervisor pattern** (agents as tools). The Supervisor reads the customer's message, gives each part to the right worker and writes the reply in Roman Urdu.

| Agent | Job | Tools |
|---|---|---|
| Supervisor | Delegates and replies | the six workers |
| Inventory | Checks stock | `check_stock` |
| Billing | Bill, discount and delivery | `get_price`, `discount_rule`, `calculator`, `delivery_charge` |
| AEO | Short Q&As for answer engines | `get_farm_facts` |
| GEO | Factual description for AI search tools | `get_farm_facts` |
| Product Care | Storage advice | `storage_tip` |
| Complaint | Records problems | `log_complaint` |

Inventory and Billing come from the earlier practice notebook. AEO, GEO, Product Care and Complaint are new, as are the last three tools.

## Setup

1. Install the packages:
   ```
   pip install -U langchain langgraph langchain-groq langchain-google-genai
   ```
2. Get a Groq or Gemini API key.
3. In the model cell, set `PROVIDER` to `"groq"` or `"gemini"` and enter your key when asked. Never save keys in the notebook.

## Running

Run the cells in this order:

1. Model setup (`llm`)
2. `show_steps`, farm data and existing tools
3. Inventory and Billing agents, with `ask_inventory` and `ask_billing`
4. New tools, new agents and their `ask_...` wrappers
5. The new Supervisor
6. Tests

## Tests

1. `Desi ghee ke liye AEO sawal-jawab aur GEO description banao.`
2. `Kal ka dahi khatta tha, complaint likhein. Aur dahi ko store kaise karun?`

Each test prints the steps the team takes.

## Safety rules

- The Supervisor has a step limit (`recursion_limit = 12`).
- The Complaint agent is instructed never to promise a refund or replacement.
- The AEO and GEO agents are instructed to avoid health claims and reviews.

## Limitations

- All data is fictional.
- Complaints are kept in memory and are lost when the notebook restarts.
- Instructions guide the agents but do not guarantee their behaviour, so check the output.
