# ⚙️ Deployment Troubleshooting for Omni AI Dashboard

This guide addresses common deployment issues and setup errors when launching Omni AI Dashboard locally or on Streamlit Cloud.

---

## 🛠️ 1. App Won’t Start

**Symptom**: Streamlit crashes with an error or shows a blank page

### ✅ Fixes:

* Check that you’re in the project root:

  ```bash
  cd OmniAI-Dashboard
  ```
* Run the app with:

  ```bash
  streamlit run main.py
  ```
* Ensure your Python version is 3.9+
* Install packages with:

  ```bash
  pip install -r requirements.txt
  ```

---

## 🔐 2. OpenAI API Key Not Found

**Symptom**: App says `openai_api_key` is missing or invalid.

### ✅ Fixes:

**Option A (Local)**:

* Set the key in your terminal:

  ```bash
  export OPENAI_API_KEY=sk-xxxxxxxxxxxx
  ```

**Option B (Streamlit Cloud)**:

* Go to your app’s **Settings > Secrets**
* Add this:

  ```toml
  openai_api_key = "sk-xxxxxxxxxxxxx"
  ```

---

## 🖼️ 3. Graph Isn’t Displaying

**Symptom**: Department diagram/graph doesn’t appear or errors out.

### ✅ Fixes:

* Ensure `networkx` and `plotly` are installed.
* Check console for traceback: it may be a formatting issue in your `departments` dictionary (e.g. trailing comma, bad key).
* Ensure each agent has a name, description, and colour-coded role.

---

## 🧠 4. Agent Doesn’t Respond

**Symptom**: Dropdown selection works but the agent gives no reply.

### ✅ Fixes:

* Ensure the agent name matches in both `departments` and `personality_profiles`
* Verify your OpenAI key hasn’t hit rate limits or expired
* Check the prompt formatting (watch for `None` or `null` in debug)

---

## 🧪 5. Streamlit Cloud Specific Issues

* **App not loading**: Ensure `main.py` is the entry point
* **Secrets not working**: Go to App Settings > Secrets > paste your OpenAI key in
* **Module errors**: Double check `requirements.txt` includes:

  ```
  ```

openai
streamlit
plotly
networkx

```

---

## 🔁 Need Help?
If you're stuck, do the following:

- Run `streamlit run main.py --logger.level=debug`
- Take a screenshot or copy the terminal log
- Submit an issue on GitHub with steps to reproduce

---

Together, we’ll make Omni AI Dashboard the new standard for AI-native companies.

```
