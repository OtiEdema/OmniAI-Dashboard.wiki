# 🧩 How to Add New Agents to Omni AI Dashboard

This guide shows how to expand your AI company by adding new agent roles or departments to your Omni AI Dashboard.

---

## ✅ Step 1: Define Agent Function & Category

Each agent needs:

* A **name key** (e.g., `contract-analyser`)
* A **description** (e.g., "Evaluates and interprets legal contract clauses")
* A **role category** (e.g., `legal`, `engineering`, `sales`)

Optionally, you can define a **personality profile** to influence the agent's tone in chat.

---

## ✅ Step 2: Add to `departments` Dictionary in `main.py`

Find the `departments = {}` section.
Locate or create a department (e.g., `legal`, `ops`, `finance`) and insert your agent:

```python
"legal": {
    "contract-analyser": ("Evaluates and interprets legal contract clauses", "legal"),
    "compliance-reviewer": ("Checks documents for regulatory compliance", "legal")
}
```

---

## ✅ Step 3: (Optional) Add Personality Profile

Find `personality_profiles = {}` and insert:

```python
"contract-analyser": "You are a precise legal agent trained to identify ambiguities and suggest clearer alternatives in contracts."
```

---

## ✅ Step 4: Test in the UI

1. Save `main.py`
2. Restart the app:

```bash
streamlit run main.py
```

3. Select the new agent from the dropdown and start chatting!

---

## ✅ Tips

* Use lowercase names with hyphens (`-`) for agent keys
* Avoid duplicate keys across departments
* You can group agents under a new department by creating a new dictionary key in `departments`
* Colour coding is automatic via the `role_colors` dictionary

---

## 🔧 Example: Add a New Agent to R\&D

```python
"r&d": {
    "prototype-ideator": ("Creates prototype concepts for emerging product lines", "engineering")
}
```

And:

```python
"prototype-ideator": "You are an R&D expert who generates futuristic product concepts with justifications."
```

---

Your new agent will now appear on the graph and chat interface.
Need help creating complex personality prompts? Just ask!
