# AI Facebook Page Assistant

A Facebook Messenger chatbot for **Bopha Khmer Kitchen**. It answers restaurant questions from a Pinecone-backed FAQ knowledge base and records table-reservation requests in Google Sheets.

The application is built with FastAPI and LangChain. It can use Gemini by default or OpenAI for chat generation.

## Features

- Meta webhook verification and incoming-message handling
- Messenger replies through the Facebook Graph API
- FAQ retrieval with Gemini embeddings and Pinecone
- Short, same-language responses guided by a restaurant-specific prompt
- Per-user, in-memory conversation history
- Reservation capture in Google Sheets
- Interactive local chat test script

## Project structure

```text
app/
  main.py              FastAPI application and health check
  webhook.py           Meta webhook endpoints
  agent.py             LangChain agent configuration
  messenger.py         Facebook Graph API client
  memory.py            In-memory conversation history
  tools/faq_search.py  Pinecone FAQ search tool
  tools/sheets.py      Google Sheets reservation tool
data/
  bopha_khmer_kitchen_faq.csv  FAQ source data
scripts/
  create_index.py      Creates the Pinecone index
  upload_faqs.py       Embeds and uploads FAQ data
  test_locally.py      Starts an interactive local chat
```

## Prerequisites

- Python 3.11 or 3.12
- A Meta/Facebook Page and Messenger app
- A Gemini API key or OpenAI API key
- A Pinecone account and API key
- A Google Cloud service account with access to the destination Google Sheet

## Installation

Create and activate a virtual environment:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
pip install gspread
```

`gspread` is used by the reservation tool and must currently be installed separately because it is not yet listed in `requirements.txt`.

## Configuration

Create a `.env` file in the project root:

```env
# LLM: gemini (default) or openai
LLM_PROVIDER=gemini
GOOGLE_API_KEY=your_gemini_api_key
OPENAI_API_KEY=

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=fanpage-faqs

# Meta Messenger
FB_VERIFY_TOKEN=choose_a_long_random_value
FB_PAGE_ACCESS_TOKEN=your_long_lived_page_access_token

# Google Sheets
GOOGLE_SHEETS_CREDENTIALS_PATH=./credentials/service-account.json
GOOGLE_SHEETS_ID=your_google_sheet_id

# Optional
LOG_LEVEL=INFO
```

Place the Google service-account JSON at `credentials/service-account.json`, or update `GOOGLE_SHEETS_CREDENTIALS_PATH`. Share the target Google Sheet with the service-account email address and use the spreadsheet ID from its URL for `GOOGLE_SHEETS_ID`.

Do not commit `.env`, page tokens, API keys, or service-account JSON files.

## Prepare the FAQ index

Review and update `data/bopha_khmer_kitchen_faq.csv`, then create and populate the Pinecone index:

```powershell
python scripts/create_index.py
python scripts/upload_faqs.py
```

The application expects a 768-dimension Pinecone index named `fanpage-faqs` by default. The upload script uses the Gemini `gemini-embedding-001` embedding model and should be run again after changing the FAQ CSV.

## Run locally

Start the API server:

```powershell
uvicorn app.main:app --reload
```

Verify it is running:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/
```

Expected response:

```json
{"status":"ok"}
```

To chat with the agent from the terminal instead of Facebook Messenger:

```powershell
python scripts/test_locally.py
```

Or send one message directly:

```powershell
python scripts/test_locally.py "What time do you open?"
```

## Configure Meta Messenger

Expose the local server through a public HTTPS tunnel during development. Configure the Meta webhook callback URL as:

```text
https://your-public-host/webhook
```

Set Meta's verify token to the same value as `FB_VERIFY_TOKEN`. Subscribe the Page to `messages` events. Meta verifies the endpoint with `GET /webhook`; customer messages are received at `POST /webhook` and answered through the Graph API.

## Notes and limitations

- Conversation history is stored only in process memory, so it is lost when the server restarts and is not shared across instances.
- FAQ search, Pinecone, and Google Sheets clients initialize at application import time. Valid service credentials are required to start the app.
- The current reservation tool arguments still use `service`, while the Bopha Khmer Kitchen prompt requests party size. Align these fields before relying on reservation automation in production.
- Confirm the configured Graph API version and Meta webhook requirements before production deployment.
---

## 🙋‍♂️ Author

**Roeun Keovisal**  
Student at IT Academy Step Cambodia  
GitHub: [https://github.com/vi3am](https://github.com/vi3am/Facebook-Assistant_ChatBot/)

---
## License

No license has been specified for this project.
