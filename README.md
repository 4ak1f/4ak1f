## Hi, I'm Aakif Mustafa Ahmad 👋

I like building things that catch what tired people miss: an invoice billed for goods that never arrived,
a spreadsheet export that quietly broke, a risky dependency hiding three levels deep.

I finished my Computer Applications degree at **Aligarh Muslim University** in 2026, and I'm looking for a
team where I can learn fast, do careful work and be someone people can rely on.

I'd rather tell you how often my code is wrong than let you find out. The first version of my invoice checker
imported **none** of 300 real invoices. It now imports 182, still gets about one line in four wrong, and its
README says so.

If something here makes you curious, say hello. A real message gets a real reply.

### What I've been building

Each example below comes from the sample files or commands in that project.

#### 🧾 [OpsLedger](https://github.com/4ak1f/opsledger), for the moment before a bill gets paid

A supplier bills for 100 bolts. Only 80 turned up. Does anyone notice?

```diff
- Hex bolt M10   billed 100, received 80     50.00 at risk
- Hex nut M10    billed at 0.95, agreed 0.80  15.00 at risk
```

OpsLedger lines up the order, the delivery note and the invoice, then points at the exact line on the page
behind each of those.

---

#### 🔎 When a Windows machine has had a bad morning: [CaseWeaver](https://github.com/4ak1f/caseweaver)

Its sample intrusion reads like this once the event log has been untangled:

```text
09:02  PowerShell starts with its command hidden in base64
09:03  └─ whoami /all            "who have I become?"
09:04  └─ a task called Updater  "I'd like to come back"
09:06  └─ memory dump of LSASS   going after passwords
09:08  └─ Security log cleared   tidying up
```

You can replay it, mark each case and export the report. Nothing leaves your machine.

---

#### 🛑 I let AI agents run commands, then wrote [AgentGuard](https://github.com/4ak1f/agentguard) so I could relax

| The agent wants to run | AgentGuard says |
|---|---|
| `git status` | ✅ go ahead |
| `git reset --hard` | ✋ ask the human first |
| `rm -rf ~/` | ⛔ absolutely not |

It works with Claude Code, Codex, Gemini CLI and Cursor. Across 88,149 tool calls from public sessions it
denied none and asked a person 92 times, so it mostly stays out of the way.

---

#### [DataSentinel](https://github.com/4ak1f/datasentinel) notices that today's export looks nothing like yesterday's

This is it complaining about a sample file I broke on purpose:

```text
ERROR   duplicate-key  order_id   2 values repeat in a unique column
ERROR   nulls          quantity   17% empty, baseline 0%
WARNING category       region     new values: sout
```

`sout`. One missing letter, and a whole region quietly splits in two.

---

#### 📦 [SupplyGraph](https://github.com/4ak1f/supplygraph) answers "fine, but which one do I fix first?"

> [!TIP]
> Point it at an old `jinja2 2.10` and it lists six known flaws, worst first. Upgrading to `3.1.6` clears
> all six.

It also shows the chain of packages that dragged the risky one into your project.

---

#### And the one that started it all: [CDMS](https://github.com/4ak1f/CDMS) 🚨

My final-year dissertation. A camera watches a crowd, a model counts heads, and a dashboard turns amber,
then red, before it gets dangerous. Built with PyTorch, YOLOv8, FastAPI and React.

<details>
<summary><b>Also from the security side of my desk</b></summary>
<br>

A Windows Sysmon malware detector, a Sysmon and Splunk lab, and
[cyber incident classification](https://github.com/4ak1f/ai-cyber-incident-classification).

</details>

### What I work with

Python, JavaScript, C, SQL · FastAPI, React, Tailwind, PostgreSQL, SQLite · PyTorch, scikit-learn, OpenCV,
YOLOv8 · Sysmon, Splunk, Kali Linux

### Say hello

📍 Aligarh, India · open to **full-time remote roles** · IELTS Academic 7.5
[LinkedIn](https://www.linkedin.com/in/aakif-mustafa-ahmad-38b8a3271/) · [Email](mailto:gm1836@myamu.ac.in)
