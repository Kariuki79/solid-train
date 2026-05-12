ALOE Property Engine: AI-Powered Property Management
An intelligent, autonomous operations engine built with n8n to handle the end-to-end lifecycle of tenant communications, maintenance triage, and vendor coordination. This system is designed to eliminate manual administrative overhead for property managers by using AI to drive decision-making and task execution.

🚀 Core Features
Intelligent AI Triage: Automatically classifies incoming tenant emails into maintenance, billing, or general inquiries using Large Language Models (LLMs).

Dynamic Routing: A centralized "Brain" workflow delegates tasks to specialized subworkflows based on intent and urgency.

Maintenance De-duplication: Checks real-time database states in Google Sheets to prevent redundant ticket creation for existing issues.

Automated Vendor Dispatch: Identifies the correct professional for a specific property and sends work orders via Gmail or SMS/WhatsApp.

24/7 Knowledge Base: Instantly answers common tenant questions (e.g., Wi-Fi, utilities) using property-specific data records.

🛠️ Tech Stack
Automation Engine: n8n (Modular Workflow Architecture).

Intelligence: OpenAI/Gemini via OpenRouter and LangChain.

Database: Google Sheets (Relational setup with Tenant, Ticket, and Knowledge Base tabs).

Communications: Gmail API, Twilio (WhatsApp/SMS).

📐 System Architecture
The engine is built on a Decoupled Microservices Model:

Main Hub: Handles ingestion, identity verification, and AI classification.

Vendor Coordinator (Subworkflow): Manages professional outreach and work order tracking.

Knowledge Base Responder (Subworkflow): Retrieves property-specific information and drafts professional tenant replies.

📖 Setup & Installation
Import Workflows: Download the .json files from this repository and import them into your n8n instance.

Configure Credentials: Set up OAuth2 for Gmail and Google Sheets, and add your API keys for the LLM provider (OpenRouter/OpenAI).

Database Setup: Use the provided ALOE_Property_Master_Template Google Sheet to structure your tenant and property data.

Activate: Toggle the workflows to 'Active' to begin 24/7 autonomous operations.

👤 Author
Kariuki Mwangi

n8n Architect specializing in AI-driven business operations.

Based in Thika, Kenya.
