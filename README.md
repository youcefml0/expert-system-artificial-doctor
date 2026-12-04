# ArtDoc AI | Rule-Based Medical Assistant

> A desktop project that demonstrates how an expert system can reason with medical rules, analyze selected symptoms, and explain the steps behind its conclusions.

<p align="center">
  <a href="./output/Artificial Doctor.zip">
    <img src="https://img.shields.io/badge/GET%20THE%20WINDOWS%20APP-Download-2563EB?style=for-the-badge&logo=windows&logoColor=white" alt="Download the Windows application">
  </a>
</p>

---

## 📌 About the Project

**ArtDoc AI** is an educational medical expert system built with Python and PyWebView. It uses a rule-based knowledge base to demonstrate two reasoning strategies:

- **Forward chaining** to derive possible conclusions from symptoms entered by the user.
- **Backward chaining** to check whether a selected disease hypothesis can be supported by the available symptoms and rules.

The application also displays a reasoning trace, so users can follow which rules were activated during an analysis.

## 🌟 What You Can Do

| Module | Description |
| --- | --- |
| 🧾 Symptom selection | Choose symptoms from the application's searchable list. |
| 🔎 Diagnosis | Run forward chaining to find conclusions supported by the selected symptoms. |
| 🧩 Reasoning history | Inspect the rules that fired and the facts derived by the engine. |
| 🎯 Hypothesis check | Select a disease and use backward chaining to test whether the symptoms support it. |
| 🛡️ Precautions | View the precautions associated with conclusions in the knowledge base. |
| 🖥️ Desktop interface | Use the HTML/CSS/JavaScript interface inside a PyWebView window. |

## 🧰 Built With

- **Python** — application and inference-engine logic
- **PyWebView** — desktop window and communication between Python and JavaScript
- **HTML, CSS and JavaScript** — user interface
- **CSV** — storage for the system's rules

## ⚙️ Set Up Locally

### Requirements

- A working Python installation
- `pywebview`
- The project's knowledge-base file: `datasets/knowledge_base.csv`

### 1. Get the source code

```bash
git clone https://github.com/an1-sxd/expert-system-artificial-doctor.git
cd expert-system-artificial-doctor
```

### 2. Create an environment (recommended)

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install the package

```bash
pip install pywebview
```

### 4. Launch ArtDoc AI

Run this command from the project directory:

```bash
python app_webview.py
```

> **Windows note:** PyWebView relies on the available web-rendering environment. If the window fails to start, check the WebView2 Runtime installation and make sure it is compatible with your Python environment.

## 🧠 How the Reasoning Engine Works

### The rules file

The engine reads `datasets/knowledge_base.csv` with Python's `csv.DictReader`. A rule includes:

- `rule_id` — unique rule identifier
- `conditions` — required facts, separated by `;`
- `conclusion` — the fact produced when every condition is satisfied
- `precautions` — precautions linked to that conclusion

### Route A: Forward chaining

Forward chaining begins with the symptoms selected by the user.

1. The selected symptoms are stored as known facts.
2. The engine checks the rules in the CSV file.
3. A rule fires when all its conditions are present.
4. Its conclusion is added to the known facts.
5. The process continues while new conclusions can be found.

The diagnosis result includes the rules that fired and the facts collected by the engine.

### Route B: Backward chaining

Backward chaining starts with a goal: the disease hypothesis selected by the user.

The engine looks for a rule that can produce that conclusion. It then checks the rule's conditions. If a condition is not already known, the engine recursively looks for another rule that can establish it.

The verification result includes whether the hypothesis could be established and a trace of the checks performed.

## 🗂️ Repository Layout

```text
expert-system-artificial-doctor/
│
├── app_webview.py       # Starts the desktop app and defines the interface
├── engine.py            # Loads rules and runs the inference methods
├── datasets/
│   └── knowledge_base.csv
├── web/                 # Interface resources
└── output/
    └── Artificial Doctor.zip  # Add the packaged app here if available
```

## ▶️ Download Package

The download badge at the top expects the packaged Windows application at:

```text
output/Artificial Doctor.zip
```

If that ZIP file is not included in the repository, the badge will not provide a working application download yet. The source-code setup instructions above can still be used to run the project locally.

## ⚠️ Important Notice

ArtDoc AI is a **learning project**, not a certified medical product. Its results depend on the rules and information contained in the knowledge base, which may be incomplete. It cannot replace a qualified healthcare professional, medical examination, or professional diagnosis. Do not use the application to make real medical decisions.
