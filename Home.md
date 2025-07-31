<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Omni AI Dashboard – Wiki Home</h1>
<blockquote>
<p>A fully autonomous AI company visualisation and interaction platform built with <strong>Streamlit</strong>, powered by <strong>OpenAI GPT-4</strong>, and structured as a modular AI agent workforce.</p>
</blockquote>
<hr>
<h3>🔍 What Is It?</h3>
<p><strong>Omni AI Dashboard</strong> is an intelligent business interface that simulates an entire company run by AI agents. Each department (Leadership, Engineering, Marketing, etc.) is made up of interactive LLM-powered agents that you can visualise, query, and delegate tasks to — all within a clean, real-time Streamlit dashboard.</p>
<hr>
<h3>🧠 Core Capabilities</h3>

Feature | Description
-- | --
👥 Agent Interaction | Chat with 50+ AI agents in real-time using OpenAI
🌐 Org Map Visualisation | Dynamic graph of all departments and their AI roles
🎭 Agent Personalities | Each agent has a tailored tone, logic, and goal
🔒 Secure API Key Storage | Streamlit secrets or environment-safe integration
📜 Chat Logging | Real-time conversation log for tracking tasks
🌈 Colour-Coded Roles | Each department has unique colour identity
🚀 Deployable to Streamlit Cloud | Launch with GitHub integration in minutes


<hr>
<h3>📂 Departments &amp; Agent Examples</h3>
<p><strong>Leadership</strong></p>
<ul>
<li>
<p><code inline="">ceo-agent</code>: Sets vision, drives strategy</p>
</li>
<li>
<p><code inline="">cto-agent</code>: Owns tech stack and innovation</p>
</li>
<li>
<p><code inline="">cfo-agent</code>: Reports forecasts, cost tracking</p>
</li>
</ul>
<p><strong>Engineering</strong></p>
<ul>
<li>
<p><code inline="">frontend-builder</code>, <code inline="">backend-orchestrator</code>, <code inline="">ai-developer</code></p>
</li>
</ul>
<p><strong>Marketing</strong></p>
<ul>
<li>
<p><code inline="">seo-optimizer</code>, <code inline="">content-strategist</code>, <code inline="">publicity-director</code></p>
</li>
</ul>
<p>...and many more.</p>
<hr>
<h3>🛠 Architecture</h3>
<p>Each agent is defined by:</p>
<ul>
<li>
<p>A department</p>
</li>
<li>
<p>A role-specific prompt/personality</p>
</li>
<li>
<p>Graph relationships to their parent department</p>
</li>
</ul>
<p>Agents are displayed via a <code inline="">NetworkX → Plotly</code> interactive diagram and chat responses are powered by the <strong>OpenAI API</strong> (ChatCompletion <code inline="">gpt-4</code>).</p>
<hr>
<h3>📦 Installation &amp; Setup</h3>
<pre><code class="language-bash">git clone https://github.com/yourusername/OmniAI-Dashboard.git
cd OmniAI-Dashboard
pip install -r requirements.txt
streamlit run main.py
</code></pre>
<p>Then open <a href="http://localhost:8501/">localhost:8501</a> in your browser.</p>
<hr>
<h3>🔐 OpenAI Integration</h3>
<p>Either set your API key in your environment:</p>
<pre><code class="language-bash">export OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxx
</code></pre>
<p>Or use <code inline="">.streamlit/secrets.toml</code>:</p>
<pre><code class="language-toml">[openai]
openai_api_key = "sk-xxxxxxxxxxxxxxxxxxxx"
</code></pre>
<hr>
<h3>🌐 Deploy to Streamlit Cloud</h3>
<p>Push your project to GitHub, go to <a href="https://streamlit.io/cloud">https://streamlit.io/cloud</a>, select the repo, and add the secret:</p>
<pre><code>openai_api_key = sk-xxxxxxxxxxxxxxxxxxxx
</code></pre>
<hr>
<h3>🧰 How to Extend</h3>
<p>You can:</p>
<ul>
<li>
<p>Add more agents under existing or new departments</p>
</li>
<li>
<p>Add new personalities to <code inline="">personality_profiles</code></p>
</li>
<li>
<p>Replace OpenAI with other LLM providers (Anthropic, Gemini, Cohere, etc.)</p>
</li>
<li>
<p>Integrate agent task logging or analytics</p>
</li>
</ul>
<hr>
<h3>📄 License</h3>
<p>This project is released under the <a href="https://chatgpt.com/blob/main/LICENSE">MIT License</a>.</p>
<hr></body></html><!--EndFragment-->
</body>
</html># 📘 Omni AI Dashboard – Wiki Home

> A fully autonomous AI company visualisation and interaction platform built with **Streamlit**, powered by **OpenAI GPT-4**, and structured as a modular AI agent workforce.

---

### 🔍 What Is It?

**Omni AI Dashboard** is an intelligent business interface that simulates an entire company run by AI agents. Each department (Leadership, Engineering, Marketing, etc.) is made up of interactive LLM-powered agents that you can visualise, query, and delegate tasks to — all within a clean, real-time Streamlit dashboard.

---

### 🧠 Core Capabilities

| Feature                              | Description                                         |
| ------------------------------------ | --------------------------------------------------- |
| 👥 **Agent Interaction**             | Chat with 50+ AI agents in real-time using OpenAI   |
| 🌐 **Org Map Visualisation**         | Dynamic graph of all departments and their AI roles |
| 🎭 **Agent Personalities**           | Each agent has a tailored tone, logic, and goal     |
| 🔒 **Secure API Key Storage**        | Streamlit secrets or environment-safe integration   |
| 📜 **Chat Logging**                  | Real-time conversation log for tracking tasks       |
| 🌈 **Colour-Coded Roles**            | Each department has unique colour identity          |
| 🚀 **Deployable to Streamlit Cloud** | Launch with GitHub integration in minutes           |

---

### 📂 Departments & Agent Examples

**Leadership**

* `ceo-agent`: Sets vision, drives strategy
* `cto-agent`: Owns tech stack and innovation
* `cfo-agent`: Reports forecasts, cost tracking

**Engineering**

* `frontend-builder`, `backend-orchestrator`, `ai-developer`

**Marketing**

* `seo-optimizer`, `content-strategist`, `publicity-director`

...and many more.

---

### 🛠 Architecture

Each agent is defined by:

* A department
* A role-specific prompt/personality
* Graph relationships to their parent department

Agents are displayed via a `NetworkX → Plotly` interactive diagram and chat responses are powered by the **OpenAI API** (ChatCompletion `gpt-4`).

---

### 📦 Installation & Setup

```bash
git clone https://github.com/yourusername/OmniAI-Dashboard.git
cd OmniAI-Dashboard
pip install -r requirements.txt
streamlit run main.py
```

Then open [[localhost:8501](http://localhost:8501/)](http://localhost:8501) in your browser.

---

### 🔐 OpenAI Integration

Either set your API key in your environment:

```bash
export OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxx
```

Or use `.streamlit/secrets.toml`:

```toml
[openai]
openai_api_key = "sk-xxxxxxxxxxxxxxxxxxxx"
```

---

### 🌐 Deploy to Streamlit Cloud

Push your project to GitHub, go to [https://streamlit.io/cloud](https://streamlit.io/cloud), select the repo, and add the secret:

```
openai_api_key = sk-xxxxxxxxxxxxxxxxxxxx
```

---

### 🧰 How to Extend

You can:

* Add more agents under existing or new departments
* Add new personalities to `personality_profiles`
* Replace OpenAI with other LLM providers (Anthropic, Gemini, Cohere, etc.)
* Integrate agent task logging or analytics

---

### 📄 License

This project is released under the [[MIT License](https://chatgpt.com/blob/main/LICENSE)](../blob/main/LICENSE).

---