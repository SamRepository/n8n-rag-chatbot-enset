# 🎓 ENSET-Skikda AI Student Assistant

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-orange?style=flat-square&logo=n8n)
![Gemini](https://img.shields.io/badge/AI-Google_Gemini-blue?style=flat-square)
![Pinecone](https://img.shields.io/badge/Vector_DB-Pinecone-lightgrey?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue?style=flat-square&logo=postgresql)

## 📖 Project Overview

This repository contains the workflow configurations and architecture documentation for the **Intelligent Student Assistance Chatbot** developed for ENSET-Skikda.

The project leverages an **Agentic AI architecture** using **Retrieval-Augmented Generation (RAG)** to provide accurate, context-aware answers to students based strictly on official university documents. It is fully orchestrated using **n8n** and deployed across multiple communication channels.

## ✨ Features

* **Multi-Channel Interface:** Interact with the bot via Telegram, Web Chat, or Email.
* **Strict RAG Grounding:** Prevents LLM hallucinations by restricting answers solely to the uploaded institutional PDFs and DOCXs.
* **Conversational Memory:** Uses PostgreSQL to remember short-term conversation context.
* **Dynamic Knowledge Base:** Automatically vectorizes and updates Pinecone indexes when administration uploads new files to Google Drive.

## 🏗️ System Architecture

1. **Orchestrator:** n8n (Self-hosted via Coolify)
2. **LLM & Embeddings:** Google Gemini API (`gemini-1.5-pro` & `text-embedding-004`)
3. **Vector Database:** Pinecone
4. **Memory Storage:** PostgreSQL

![System Architecture](docs/architecture.png)

## 🚀 Quick Start (Importing the Workflow)

To run this project locally or on your own server:

1. Ensure you have an instance of [n8n](https://n8n.io) installed and running.
2. Clone this repository.
3. Open your n8n workspace, click **Workflows** -> **Import from File**.
4. Select the `workflows/n8n-rag-workflow.json` file.
5. Configure your API credentials inside n8n for:
   * Google Gemini API
   * Pinecone API (also set the `PINECONE_API_KEY` environment variable — two HTTP Request nodes read it via `{{ $env.PINECONE_API_KEY }}`)
   * Telegram Bot API
   * Google Drive (OAuth2)
   * PostgreSQL Credentials

> 🔐 **Security note:** This workflow contains **no hard-coded secrets**. n8n native nodes use the credential store; the raw HTTP Request nodes read the Pinecone key from an environment variable. Never commit real API keys to the repository.

## 🐳 Deployment via Coolify

The entire stack is self-hosted on a VPS using [Coolify](https://coolify.io), an open-source, self-hostable PaaS that manages Docker deployments, reverse proxying, and automatic TLS certificates. This makes the system fully reproducible on any Ubuntu/Debian server.

### 1. Infrastructure Overview

| Component            | Role                                            | Coolify Resource Type    |
| :------------------- | :---------------------------------------------- | :----------------------- |
| **n8n**        | Workflow orchestrator & webhook host            | Service / Docker Compose |
| **PostgreSQL** | Conversational memory + n8n internal DB         | Database (1-click)       |
| **Traefik**    | Reverse proxy + automatic HTTPS (Let's Encrypt) | Built into Coolify       |

### 2. Reverse Proxy & HTTPS

Coolify ships with **Traefik** as its default reverse proxy. When a domain (e.g. `n8n.enset-skikda.dz:8000`) is assigned to the n8n resource, Coolify automatically:

* Routes external traffic to the n8n container.
* Provisions and renews a **Let's Encrypt** TLS certificate.
* Exposes the public **Webhook URLs** over HTTPS — required for the Telegram and Web Chat triggers to receive callbacks.

> ⚠️ **Critical:** n8n must be told its public address so generated webhook URLs are correct. Set the environment variable `WEBHOOK_URL=https://n8n.enset-skikda.dz:8000/` (matching the domain and port configured in Coolify). Without this, Telegram/webhook callbacks will fail.

### 3. Deploying with Docker Compose

The n8n + PostgreSQL stack can be deployed as a single **Docker Compose** resource inside Coolify. Create a new resource → *Docker Compose* → paste the configuration below:

```yaml
services:
  postgres:
    image: postgres:16
    restart: always
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  n8n:
    image: n8nio/n8n:latest
    restart: always
    depends_on:
      - postgres
    environment:
      # --- Public address (Traefik-managed domain) ---
      - WEBHOOK_URL=https://n8n.enset-skikda.dz:8000/
      - N8N_HOST=n8n.enset-skikda.dz
      - N8N_PROTOCOL=https
      - N8N_PORT=5678
      # --- Encryption key (keep secret & stable) ---
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      # --- Pinecone key consumed by the HTTP Request nodes ---
      - PINECONE_API_KEY=${PINECONE_API_KEY}
      # --- Persist n8n data in PostgreSQL ---
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=${POSTGRES_DB}
      - DB_POSTGRESDB_USER=${POSTGRES_USER}
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
      - GENERIC_TIMEZONE=Africa/Algiers
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  postgres_data:
  n8n_data:
```

### 4. Environment Variables

Set these as **secrets** in the Coolify resource (never commit real values):

| Variable               | Description                                                                                                    |
| :--------------------- | :------------------------------------------------------------------------------------------------------------- |
| `POSTGRES_USER`      | PostgreSQL username                                                                                            |
| `POSTGRES_PASSWORD`  | PostgreSQL password                                                                                            |
| `POSTGRES_DB`        | Database name (e.g.`n8n`)                                                                                    |
| `N8N_ENCRYPTION_KEY` | Stable 32+ char key used by n8n to encrypt stored credentials                                                  |
| `PINECONE_API_KEY`   | Pinecone API key, read by the `Api-Key` header in the HTTP Request nodes via `{{ $env.PINECONE_API_KEY }}` |

### 5. Deployment Steps

1. Install Coolify on the VPS (`curl -fsSL https://cdn.coollabs.io/coolify/install.sh \| bash`).
2. Point a DNS `A` record (e.g. `n8n.enset-skikda.dz`) at the server's public IP.
3. In Coolify, create a new project → add the **Docker Compose** resource above.
4. Set the domain on the n8n service and the secrets listed in step 4.
5. Click **Deploy** — Coolify builds the containers and Traefik issues the TLS certificate.
6. Open `https://your-domain/` and import `workflows/n8n-rag-workflow.json`.

> 📌 **Note for our deployment:** Adjust the domain, image tag, and resource type to match your actual Coolify configuration. If you used Coolify's **1-click n8n + PostgreSQL services** instead of this Compose file, the same environment variables apply — set them in each service's *Environment Variables* tab.

## 🌐 Live Access

The assistant is publicly accessible through three communication interfaces:

* **Telegram Bot:** @ensetskikda\_1bot
* **Web Chat Interface:** 
* **Email Assistant:** ensetskikda609@gmail.com

## 👨‍💻 Authors

* **Yasser Lakehal**
* **Akram Belhaoues**
* Supervisor: **Dr. Sellami Samir**

Developed for the Department of Mathematics and Computer Science, ENSET-Skikda (Academic Year 2025/2026).
