![AI Gmail banner](assets/readme/banner.png)

# AI Gmail

![Language: Python 3.11+](https://img.shields.io/badge/Language-Python_3.11+-8E2436?style=flat-square) ![Platform: Local web app](https://img.shields.io/badge/Platform-Local_web_app-8E2436?style=flat-square) ![Context: Hackathon](https://img.shields.io/badge/Context-Hackathon-8E2436?style=flat-square) ![Status: Prototype](https://img.shields.io/badge/Status-Prototype-8E2436?style=flat-square)

An inbox that reads, groups and prioritises email with a language model. It highlights urgent messages, separates promotions, and shows a dashboard of the conversations that still need a response.

[Watch the overview](https://youtu.be/-0G-lnpHp18)

## Overview

A busy inbox hides important messages among newsletters and notifications. AI Gmail addresses this by answering three questions about every email: what it concerns, whether it is urgent, and what action it requires. The answers appear beside the message, and related emails are collected into follow-up cards.

The application was built for the Pfizer Hackathon 2026. It requests **read-only** access to Gmail, so it cannot send, change or delete email. Replies open in Gmail, where the user reviews and sends them.

## Features

- **Automatic grouping** by organisation or subject, such as a bank, a university or a delivery service.
- **Status labels** for every message: Urgent, Spam, No action, Reply, Pay, Book or Follow-up.
- **One-sentence summaries** in the inbox list.
- **Follow-up dashboard** with the current status, next step and last update for each active topic.
- **Suggested replies** that open in a prefilled Gmail window.
- **Filters and search** by topic, status, sender, subject or summary.
- **Local cache,** so each email is classified only once.

## Screenshots

The inbox, with the follow-up dashboard beside it:

![Inbox with status labels and three follow-up cards](assets/readme/inbox-and-dashboard.png)

An open email with a suggested reply:

![Email view with a summary and a suggested reply](assets/readme/suggested-reply.png)

*The emails, organisations and AI responses shown are fictional sample data.*

## How it works

```mermaid
flowchart TD
    A[Gmail API<br/>read-only] --> B[Load message details]
    B --> C{Already classified?}
    C -->|Yes| D[(SQLite cache)]
    C -->|No| E[Send up to 25 emails<br/>to the language model]
    E --> F[Check and clean the JSON reply]
    F --> D
    D --> G[Inbox with labels and summaries]
    D --> H{Topic has two or more<br/>emails needing action?}
    H -->|Yes| I[Create a follow-up card]
    I --> J[Dashboard]
    G --> K[Open an email]
    K --> L[Draft a reply on request]
    L --> M[User reviews and sends in Gmail]
```

1. The application loads the sender, subject, date and preview text of recent emails.
2. Emails without a stored result are sent to the model in groups of 25.
3. The model returns a topic, urgency, spam flag, summary, action and confidence value for each email.
4. The results are checked, stored and displayed.
5. Topics with at least two emails that require action become cards on the dashboard.

## Code walkthrough

| File | Responsibility |
| --- | --- |
| `app.py` | Streamlit interface, filters, synchronisation and dashboard |
| `gmail_client.py` | Google sign-in and message retrieval |
| `llm_triage.py` | Classifies groups of emails |
| `followup_ai.py` | Produces the dashboard cards |
| `storage.py` | Reads and writes the SQLite cache |
| `utils.py` | Model connection, JSON extraction and topic formatting |
| `topic_summary.py` | Summarises a topic; not yet connected to the interface |

**Permission is limited at the source.** The application requests a single Gmail scope, so Google itself prevents any change to the mailbox:

```python
SCOPES = ["https://www.googleapis.com/auth/gmail.readonly"]
```

**Model output is never trusted directly.** Language models can return unexpected values. Each field is checked against the permitted options and replaced with a safe default when necessary:

```python
action = it.get("action", "Read")
if action not in ACTIONS:
    action = "Read"
```

**Existing topics are reused.** The prompt includes up to 60 topic names that are already in use. This encourages the model to place a new email under "University" rather than create "Uni" or "University Emails".

**Cards are rebuilt only when a topic changes.** Each card stores a signature made from the topic, its newest email and the number of emails. If the signature is unchanged, the stored card is used and no request is sent:

```python
return f"{topic}:{newest}:{len(ids)}"
```

## Getting started

### Requirements

- Python 3.11 or later
- A Google Cloud project with the [Gmail API](https://developers.google.com/workspace/gmail/api/quickstart/python) enabled
- A [DeepSeek API](https://platform.deepseek.com/) key

### Installation

```bash
git clone https://github.com/Ibrahim-Amro/AI-Integrated-in-Gmail-Pfizer-Hackathon-2026.git
cd AI-Integrated-in-Gmail-Pfizer-Hackathon-2026
python -m venv .venv
```

Activate the environment and install the packages:

```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# macOS or Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### Configuration

1. In Google Cloud, create an OAuth client of type **Desktop app**. Download the file and save it in the project folder as `credentials.json`.
2. Create a file named `.env` containing the API key:

```text
DEEPSEEK_API_KEY=your_key_here
```

Both files are excluded from Git and must remain private.

### Run the application

```bash
streamlit run app.py
```

On first use, a browser window requests permission to read Gmail.

## Testing

The repository does not include automated tests. To check the main functions manually:

1. Start with 20 emails, using the **Emails to load** control, and confirm that each receives a label.
2. Restart the application and confirm that the labels appear without a delay.
3. Mark a dashboard card as complete, then enable **Show completed tasks** to find it.

## Limitations

- **Email content leaves the computer.** The sender, subject, date and preview of each loaded email are sent to DeepSeek. Drafting a reply also sends up to 3,000 characters of the message. The application should not be used with confidential mail.
- **"AI accuracy" is the model's own confidence.** It is not a measured accuracy rate.
- **The promotion filter is broad.** It searches for short terms such as "off" and "%", so a genuine email containing "office" can be labelled as spam.
- **New mail is checked when the page is used,** at most once every 25 seconds. The planned background refresh depends on a function that Streamlit does not provide.
- **`.env.example` contains an outdated variable name.** Use `DEEPSEEK_API_KEY`, as shown above.

## Credits and licence

Created by Ibrahim Amro for the Pfizer Hackathon 2026. Built with [Streamlit](https://streamlit.io/), the Gmail API and DeepSeek. This is an independent project and is not a product of, or endorsed by, Pfizer or Google. This repository does not currently include an open-source licence.

## More projects

| Project | Summary | Technology |
| --- | --- | --- |
| [ArduLab 3D](https://ia582.brighton.domains/ardulab/) (live site) | Virtual Arduino laboratory that runs in the browser | JavaScript, three.js |
| [Observatory](https://github.com/Ibrahim-Amro/Observatory-Browser-Privacy-Lab) | Interactive lesson on what websites can observe | JavaScript, PHP |
| [Pre-Shipment](https://github.com/Ibrahim-Amro/pre-shipment-prototype) | Workspace for user acceptance testing | JavaScript, Node.js |
| [Auto Reject Cookies](https://github.com/Ibrahim-Amro/Additional-Cookies-Auto-Reject) | Browser extension that declines optional cookies | JavaScript |
| [Contactless ATM Simulator](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project) | Desktop ATM with NFC card sign-in | Java, JavaFX, MySQL |
| [NFC Card Reader](https://github.com/Ibrahim-Amro/APK_NFC_Reader) | Android companion app for the ATM | Java, Android |
| [AI Gmail](https://github.com/Ibrahim-Amro/AI-Integrated-in-Gmail-Pfizer-Hackathon-2026) | Inbox triage and follow-up dashboard | Python, Streamlit |
| [Driving Test Slot Checker](https://github.com/Ibrahim-Amro/UK-Driving-Test-Finder) | Archived study in browser automation | JavaScript |
| [Employee Time Tracker](https://github.com/Ibrahim-Amro/Hours-counting-Sample) | Clock-in application with printed receipts | Python, Tkinter |
| [Store Inventory](https://github.com/Ibrahim-Amro/Store-Inventory) | Stock management application | Java, JavaFX, MySQL |

---

**Ibrahim Amro** · BSc (Hons) Computer Science with Artificial Intelligence, University of Brighton · [GitHub](https://github.com/Ibrahim-Amro) · [LinkedIn](https://www.linkedin.com/in/ibrahimamro/)
