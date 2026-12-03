## Mohammed Manalodi Abdullatif

**Applied AI Engineer.** I build AI systems that connect to the software businesses already run on: ERPs, CRMs, databases, messaging and documents.

Associate AI Engineer · B.Tech in AI & Data Science (KTU) · Kerala, India

[LinkedIn](https://linkedin.com/in/mohammedmanalodi) · [ordro.in](https://ordro.in)

---

### About

Most of my work sits where models meet business software. A language model is only useful to a company once it can read their invoices, look up a customer in their ERP, draft a quotation and hand the result to a person who can act on it. That plumbing is the part I like: APIs, tool calling, queues, storage, OCR, and the testing that tells you whether any of it actually works.

I work across the whole loop: understanding the problem, researching approaches, designing the architecture, building it, and debugging it once real data arrives. Python is my main language.

### Experience

**Associate AI Engineer**

- **AI CRM (Brew93).** Backend services for an AI-powered CRM: ERPNext integration over MCP, speech features with Sarvam AI, WhatsApp and voice messaging through Twilio and Interakt, and model calls routed across Anthropic, Groq and local Ollama models.
- **AI for ERPNext and Frappe.** MCP servers and connectors that give AI assistants access to ERPNext data, RAG over enterprise knowledge, and AI-assisted flows for leads, opportunities and quotations.
- **Document intelligence.** OCR pipelines with PaddleOCR for invoices and business cards, extracting structured data with rules first and an LLM only where it earns its cost.
- **Engineering and research.** Evaluating asynchronous processing with RabbitMQ and object storage with MinIO, testing AI workflows, interviewing AI engineering candidates, and setting and reviewing exploration work for OCR interns.

### Building on my own

**[Ordro](https://ordro.in)** · *active, with a cofounder*
Online ordering over WhatsApp, with no app for the customer to install. Businesses get a storefront and catalogue; customers browse, add to a cart and check out, and the order and its status updates go through WhatsApp. Under the hood it's a multi-tenant system with merchants, shops, catalogues, SKUs and inventory, product modifiers, tax rules, cash-on-delivery settings and Razorpay payments. Aimed at restaurants, cafés, grocers and Instagram and WhatsApp sellers.

### Open source

| | |
|---|---|
| [**ai-frappe-builder**](https://github.com/mohammedmanalodi/ai-frappe-builder) | Ten cooperating agents that turn a plain-English business spec into an installable Frappe v15 app. A deterministic validator checks the schema without an LLM, changes are applied as JSON patches rather than full regeneration, and the result is tested on a real bench. |
| [**Invoice-Data-Extractor**](https://github.com/mohammedmanalodi/Invoice-Data-Extractor) | Photo of a GST invoice in, structured JSON and CSV out. PaddleOCR reads the text and Mistral-7B picks out the fields. |
| [**LicensePlateAnalyzer**](https://github.com/mohammedmanalodi/LicensePlateAnalyzer) | Reads Indian number plates from traffic video with YOLOv8 and Tesseract, and logs each plate with the state it's registered in. |
| [**chatbot**](https://github.com/mohammedmanalodi/chatbot) | A college help-desk chatbot: Llama 2 fine-tuned with LoRA on student questions through Hugging Face AutoTrain. |
| [**desi-mom**](https://github.com/mohammedmanalodi/desi-mom) | A shell hook that answers failed commands with a desi mom's opinion, in Hindi or Malayalam. Built for fun. |

### Tools

**Day to day:** Python · SQL · JavaScript · Frappe / ERPNext · REST APIs · MCP · Docker

**AI and ML:** PyTorch · Hugging Face · OpenCV · PaddleOCR · scikit-learn · TensorFlow / Keras · RAG · tool calling and agents

**Models and providers:** Anthropic Claude · OpenAI · Google Gemini · Groq · Ollama · Sarvam AI

**Infrastructure I've worked with:** RabbitMQ · MinIO

**Data:** Power BI · Tableau · R

### What I'm interested in

Agents that do real work inside business systems, MCP and tool integration, RAG that stays accurate on messy company data, document intelligence, and what it takes to run all of this reliably in production.

### What I'm working on getting better at

System design and distributed systems, backend engineering, data structures and algorithms, deep learning and LLM internals, and deploying and running models in the cloud.

Certifications: Google Data Analytics · Google AI Essentials

---

<sub>Open to conversations about applied AI, enterprise automation and building products. Easiest to reach on [LinkedIn](https://linkedin.com/in/mohammedmanalodi).</sub>
