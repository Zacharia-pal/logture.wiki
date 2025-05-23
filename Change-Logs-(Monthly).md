## 🗓️ Update: 21/05/2025

### 🔍 Summary

* **Jinja templating** implementation in **vFinance software** in progress.
* **Hub production server** now fully running and documentation completed.
* **Odoo prototype** exploration started, but faced limitations.
* Investigating **CRM build vs. Odoo** tradeoffs, with concerns about scalability and team capacity.
* Diving into **DAGs (Airflow)** for advanced automation logic.
* Working with **Jira** to resolve **Backbone Work Sync** bugs and permission issues.
* In contact with **Atlassian support** for solving legacy account problems impacting sync.
* Repo transfer blocked due to **collaborator seat limits**, pending decision from **Filip Heens**.

---

### 🧾 Jinja Templating in vFinance

Currently developing **Jinja-based templating** features within the **vFinance** system. This aims to improve the flexibility of document generation workflows.

---

### 🖥️ Hub Server Deployment

The **Hub production server** is officially up and running. All relevant documentation has been completed and shared with stakeholders.

---

### 🧪 Odoo Prototype (WIP)

An initial prototype in **Odoo** is being created to evaluate the platform’s potential. However, there are **notable caveats**:

* Odoo Online has **API limitations** and **no direct Python scripting** (except limited automations).
* Database tables can be **manually added** but **not deleted**, making error correction risky.
* Despite limitations, Odoo remains a solid candidate if we find workarounds and present a convincing case to **DC**, who currently **doesn’t support a CRM need**—even though it’s self-evident for digital operations.

---

### 🧠 CRM Ideas vs. Resources

The idea of building an **in-house CRM** remains attractive, particularly from a **long-term cost** perspective. However:

* Our **Digital Operations** team is currently **under-resourced** to maintain such a system.
* Even with promising architecture ideas, scalability and maintenance need to be realistically considered.

---

### 🌀 Airflow DAG Exploration

Digging into **Airflow DAGs** for better control over process automation, aiming to expand understanding and potential custom implementations.

---

### 🐞 Jira & Backbone Work Sync Bug

Significant issues encountered with **Jira Backbone Work Sync**, specifically:

* Backbone sync suddenly stopped working properly.
* Temporary fix by Joachim (relinking work items) did not resolve root issue.
* Found that the **sync user** was using a **legacy account**.
* Atlassian’s permission helper confirmed mismatch between **assigned and effective permissions**.
* Raised a support ticket—Atlassian confirmed it could be due to the legacy account.
* After following step-by-step guidance to **update the user**, sync partially resumed (e.g., PLVFIN-2104 showed delayed comment floods from Vortex).
* Issue returned, likely tied to recent **Atlassian update**.

Despite the app showing all permissions as active, this might be a **backend bug** or a **sync inconsistency** on **Vortex’s side**. A **joint session** with them is advised to trace permission propagation and confirm app integration integrity.

---

### 🔄 GitHub Repository Transfer
Currently blocked from proceeding with a GitHub repo transfer due to a lack of available collaborator seats. Awaiting feedback and decision from Filip Heens to move forward.

---
---

## 🗓️ Update: 17/04/2025

### 🔍 Summary

- Starting **personal work log** to share **POV** and **ideas**.
- Introducing a **biweekly remote work day** (**Wednesday** or **Thursday**).
- **Confluenz project** on hold pending evaluation of **Odoo’s integrated tools**.
- Adopting **structured calendar blocks** for better **task management**.
- New Wiki with Sidebar: https://github.com/Zacharia-pal/DocLibPub/wiki

---

This is my first log.

I am logging from now on so anyone can see my POV and ideas.

I am writing in English because IT = we know English.

---

### 🏠 Work from Home

I will be working from home **one day a week**, either **Wednesday or Thursday**, on a **biweekly recurring** basis.

---

### 🛠️ Confluenz Project (Status: On Hold)

The **Confluenz project** (an in-house Confluence-like app that is free) is **temporarily on hold**.

Reason:
- Odoo might have an **integrated documentation solution** that could offer similar functionality **without additional cost**.
- If needed, we might **combine Odoo with Confluenz**, since Odoo allows custom apps if you can code in Python.

This option may provide us with both flexibility and cost-effectiveness.

---

### 🧩 Work Structure Improvements

Following Vincent’s advice, I’ll start using **calendar blocks** to organize my tasks more clearly and improve focus and structure throughout the day.

---
---
