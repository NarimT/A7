# AT82.05 — Artificial Intelligence: Natural Language Understanding (NLU)
## Assignment 7: MCP-Server, AI Agent, and External Tool Integration

**Student ID:** st125983  
**Course:** AT82.05 NLU — Asian Institute of Technology  
**Updated:** March 2026

---

## Task 1: MCP Infrastructure & Server Setup
 
### Overview
 
This task establishes the foundational AI Agent infrastructure using the **Model Context Protocol (MCP)**. n8n is deployed locally via Docker and exposed to the internet using ngrok. Two separate workflows are created: an **MCP Server** that exposes internal tools, and an **AI Agent Client** that connects to those tools and responds to user queries through an LLM.
 
---
 
### 1.1 Workflow Architecture
 
```
[Internet]
    │
  ngrok (public tunnel)
    │
  localhost:5678 (n8n via Docker)
    │
    ├── Workflow A: MCP Server
    │       └── MCP Trigger → Calculator Tool
    │                       → Date/Time Tool
    │                       → Code Tool
    │
    └── Workflow B: AI Agent Client
            └── Chat Trigger → AI Agent → MCP Client (→ MCP Server Production URL)
                                  │
                          ┌───────┴────────┐
                      LLM Model     Simple Memory
```
 
---
 
### 1.1 Server Deployment: Docker + ngrok (0.5 points)
 
n8n was deployed locally using **Docker** with the official `n8nio/n8n` image. The following environment variables were configured to ensure the instance is accessible via a public URL:
 
```env
N8N_EDITOR_BASE_URL=https://<ngrok-id>.ngrok-free.app
WEBHOOK_URL=https://<ngrok-id>.ngrok-free.app
```
 
**ngrok** was used to create a secure tunnel exposing the local n8n instance to the internet:
 
```bash
ngrok http 5678
```
 
This produced a public Production URL used for all MCP and webhook communications. The tunnel was verified by accessing the n8n editor from the ngrok URL in a browser.
 
> **Screenshot 1.1a — n8n running in Docker (terminal output)**

![Docker n8n running](images_for_task1/docker.png)
 
> **Screenshot 1.1b — ngrok tunnel active showing public URL**
 
![ngrok tunnel](images_for_task1/ngrok.png)
 
---
 
### 1.2 MCP Server Workflow (1 point)
 
A dedicated n8n workflow was created to act as an **MCP Server**. The workflow uses an **MCP Server Trigger** node as its entry point, which automatically exposes a Production URL (SSE endpoint) that MCP clients can connect to.
 
#### Tools Implemented
 
Three internal tools were implemented inside the MCP Server workflow:
 
| Tool | Description |
|---|---|
| **Calculator** | Evaluates mathematical expressions provided as input |
| **Date/Time** | Returns the current date and time in a specified format |
| **Code Tool** | Code Tool executes JavaScript code snippets. |
 
The workflow was **published and set to Active**, making the tools discoverable via the MCP Production URL endpoint.
 
> **Screenshot 1.2a — MCP Server workflow canvas showing MCP Trigger and all 3 tools**
 
![MCP Server workflow](images_for_task1/mcp1.png)
 
> **Screenshot 1.2b — MCP Server Trigger node showing the Production URL**
 
![MCP Trigger Production URL](images_for_task1/production.png)
 
> **Screenshot 1.2c — MCP Server workflow set to Active**

![MCP Server active](images_for_task1/mcp2.png)
 
---
 
### 1.3 AI Agent Client (1.5 points)
 
A second, separate n8n workflow was created as the **AI Agent Client**. This workflow receives chat messages, processes them through an LLM-powered agent, and uses the MCP Client tool to call tools on the MCP Server.
 
#### Configuration
 
| Component | Setting |
|---|---|
| **Trigger** | When Chat Message Received |
| **LLM Model** | Groq (`llama3.3-70b-versatile`) — free API |
| **Memory** | Simple Memory (context window: 5 messages) |
| **Tool** | MCP Client connected to MCP Server Production URL |
 
The **MCP Client** node was configured with the Production URL (SSE endpoint) copied from the MCP Server Trigger. This allows the AI Agent to discover and call all three tools (Calculator, Date/Time, Code) automatically.
 
> **Screenshot 1.3a — AI Agent workflow canvas showing all connected components**
 

![AI Agent workflow](images_for_task1/ai_agent_workflow.png)
 
> **Screenshot 1.3b — MCP Client node settings showing the Production URL**
 
![MCP Client settings](images_for_task1/url.png)
 
> **Screenshot 1.3c — Groq model and Simple Memory configured**
 
![Groq model config](images_for_task1/groq_model.png)
> **Note on Window Buffer Memory:** The assignment specifies Window Buffer Memory. The n8n version deployed (v2.13.4) does not include this option — available memory
 
#### Verification — Agent Using MCP Tools
 
The agent was tested via the n8n built-in chat interface. The following queries were used to verify that the agent correctly calls each MCP tool:
 
| Query | Expected Tool Called | Result |
|---|---|---|
| `"2+2"` | Calculator | Returned correct result |

> **Screenshot 1.3d — n8n chat showing agent response using MCP tools**
 
![Agent chat verification](images_for_task1/response.png)
 
> **Screenshot 1.3e — Execution log showing successful MCP tool call**
 
![Execution log](images_for_task1/log.png)

----

## Task 2: Telegram & Google Calendar Integration

### Overview

This task extends the AI Agent built in Task 1 by connecting it to **Telegram** (for real-time messaging) and **Google Calendar** (for event management). The agent receives natural language commands via Telegram, interprets them using an LLM (Groq), and autonomously creates and retrieves calendar events — demonstrating practical NLU in a real-world agentic pipeline.

---

### 2.1 Workflow Architecture

The final n8n workflow consists of the following nodes connected in sequence:

```
Telegram Trigger → AI Agent → Send a Text Message (Telegram)
                      |
              ┌───────┼────────┐
         Groq Model  Memory  Google Calendar Tool
```

| Node | Role |
|---|---|
| Telegram Trigger | Listens for incoming messages from the user's Telegram bot |
| AI Agent | Core reasoning engine powered by Groq LLM |
| Simple Memory | Maintains conversation context across multiple turns |
| Google Calendar Tool | Creates and reads events via OAuth2 API |
| Send a Text Message | Sends the agent's reply back to the user on Telegram |

---

### 2.2 Telegram Bot Setup (0.5 points)

A Telegram bot was created using **@BotFather** with the `/newbot` command. The generated API token was configured as a credential in n8n. The **Telegram Trigger** node was set to listen for `message` updates, allowing the agent to receive any text message sent to the bot.

The **Send a Text Message** node was configured with:
- **Chat ID:** `{{ $('Telegram Trigger').item.json.message.chat.id }}`
- **Text:** `{{ $json.output }}`

This ensures every agent response is delivered back to the correct Telegram chat.

> **Screenshot 2.2 — Telegram Trigger node configuration**

![image](images/telegram.png)


---

### 2.3 Google Calendar Integration (0.5 points)

Google Calendar was integrated into the AI Agent as a **Tool** node using OAuth2 credentials. The setup involved:

1. Creating a project in **Google Cloud Console**
2. Enabling the **Google Calendar API**
3. Configuring the **OAuth consent screen** (External, test user: st125983@ait.asia)
4. Creating an **OAuth 2.0 Client ID** (Web application) with the n8n callback URI
5. Connecting the credential in n8n via **Sign in with Google**

The Google Calendar tool was added to the AI Agent's tool list, giving the agent the capability to **create**, **read**, and **manage** calendar events dynamically based on user instructions.

The following **system prompt** was configured in the AI Agent to ensure consistent and well-formatted event creation:

```
You are a helpful assistant that can manage Google Calendar events.
When creating calendar events, always use ISO 8601 datetime format 
with timezone offset +07:00 (Bangkok time).
Example: 2026-04-07T09:00:00+07:00

For project phase events, create them as full-day or multi-day events 
with clear titles like "Phase 1: Literature Review".
```

> **Screenshot 2.3 — AI Agent workflow showing all connected tools**

![image](images/full_workflow.png)


---

### 2.4 Automated Project Scheduling (1 point)

#### Prompt Used

The following command was sent to the agent via Telegram to trigger automated project scheduling:

> *"Please create a 4-phase project schedule for my research project. Phase 1: Literature Review from April 7 to April 11. Phase 2: Project Proposal from April 14 to April 18. Phase 3: Update Progress from April 21 to May 2. Phase 4: Final Presentation from May 5 to May 9. All events should be in Bangkok time."*

#### Agent Response

The agent successfully interpreted the command and called the Google Calendar tool four times — once per phase — creating each event with the correct title, start date, and end date. The agent then confirmed all four events in its Telegram reply.

| Phase | Event Title | Dates |
|---|---|---|
| 1st | Phase 1: Literature Review | Apr 7 – Apr 11 |
| 2nd | Phase 2: Project Proposal | Apr 14 – Apr 18 |
| 3rd | Phase 3: Update Progress | Apr 21 – May 2 |
| 4th | Phase 4: Final (Presentation) | May 5 – May 9 |

> **Screenshot 2.4a — Telegram conversation: scheduling command and agent confirmation**

![image](images/telegram_response.png)

> **Screenshot 2.4b — Google Calendar showing all 4 project phase events**

![image](images/calendar1.png)

![image](images/calendar2.png)
> **Note:** The duplicate entry `4th Phase: Final Presentation` visible on May 10–11 in the calendar screenshot was created during an earlier test execution while debugging the Google Calendar API connection.

> **Demo**
![image](images/calendardemo.gif)

---

### 2.5 Interaction Verification (1 point)

To verify that the events were correctly stored on Google Calendar, a follow-up query was sent to the agent via Telegram:

> *"Can you check my Google Calendar and list all the project phases I have scheduled?"*

The agent used the Google Calendar read capability to retrieve all four events and replied with a structured summary, confirming each phase title and its scheduled dates. This demonstrates that the agent can both **write** (create events) and **read** (retrieve and report events) from Google Calendar using natural language.

> **Screenshot 2.5a — Telegram conversation: verification query and agent's reply**

![image](images/telegram_response2.png)

> **Screenshot 2.5b — n8n Execution log showing successful run**

![image](images/n8n2.png)

> **Demo**

![image](images/summarydemo2.gif)

---

### Tools & Technologies Used

- **n8n** (self-hosted via Docker, localhost:5678)
- **ngrok** (public tunnel for webhook access)
- **Telegram Bot API** (via @BotFather)
- **Groq API** (free LLM — `llama3.3-70b-versatile`)
- **Google Calendar API** (OAuth2, Google Cloud Console)
- **Simple Memory** (context window: 5 messages)