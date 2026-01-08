# Mendix GenAI Secure Banking Agent

A proof of concept demonstrating how **Mendix** and **Generative AI agents** can be combined to build a **secure, enterprise-ready conversational banking assistant**.

This project showcases how AI can handle customer conversations while **Mendix controls validation, security, and data updates** using microflows and OTP verification.

---

## 🚀 Overview

In traditional banking applications, customer support teams handle a large number of repetitive requests such as:
- Answering basic account-related questions
- Updating customer contact details like mobile number or email

This POC replaces manual handling with a **GenAI-powered conversational agent**, while ensuring that **all sensitive operations remain securely managed by Mendix workflows**.

---

## 🎯 Key Capabilities

- 🤖 Conversational AI agent integrated into a Mendix application
- 📚 Knowledge-base–driven responses (no hallucination)
- 🔐 Secure OTP-based verification before any data update
- 📱 Mobile number update via chat
- 📧 Email ID update via chat
- 🧠 Clear separation of responsibilities:
  - AI → Conversation & understanding
  - Mendix → Validation, security, and database updates

---

## 🏗️ High-Level Architecture

1. **Mendix UI**
   - Chat interface for user interaction
2. **GenAI Agent**
   - Answers questions using an attached knowledge base
   - Detects intent (informational vs update request)
3. **Knowledge Base**
   - Stores approved banking FAQs and policies
4. **Mendix Microflows**
   - OTP generation and verification
   - Customer data validation
   - Secure database updates

> ⚠️ The AI agent never directly updates data.  
> All updates are performed only through verified Mendix microflows.

---

## 🔄 Functional Flow

### 1️⃣ Informational Queries
- User asks a banking-related question
- Agent responds strictly using the knowledge base
- If information is unavailable, agent responds accordingly

### 2️⃣ Mobile / Email Update Request
- User requests to update contact details
- Agent requests confirmation
- OTP is sent to the registered contact
- OTP is verified using Mendix microflow
- Data is updated securely in the database
- User receives confirmation

---

## 🔐 Security Design Principles

- No direct database access from AI
- OTP verification is mandatory for sensitive updates
- Microflow-driven validation
- Role-based access control inside Mendix
- Knowledge base grounding to prevent hallucination

---

## 🧪 Use Case Demonstrated

**Banking Customer Support Automation**

- Reduce manual support workload
- Improve customer experience
- Maintain compliance and auditability
- Enable safe AI adoption in enterprise environments

---

## 🛠️ Technology Stack

- **Mendix** (Low-code application platform)
- **Generative AI Agent** (via Mendix GenAI capabilities)
- **Mendix Knowledge Base**
- **Mendix Microflows**
- OTP service (SMS / Email – configurable)

---

## 🎥 Demo & Media

- 🎬 YouTube Demo: https://youtu.be/DZfiKYvuQEs
- 🔗 LinkedIn Short Demo: *Coming soon*

---

## 📌 Why This Approach Works for Enterprises

- AI is used where it adds value (conversation & intelligence)
- Business logic and security remain deterministic
- Fully auditable and extensible
- Suitable for regulated industries like banking and finance

---

## 🚧 Disclaimer

This project is a **Proof of Concept** and is not intended for direct production use without further security hardening, compliance checks, and performance testing.

---

## 🤝 Contributions

This repository is currently a personal POC.  
Suggestions, discussions, and improvements are welcome.

---

## 📬 Contact

If you’d like to discuss this project, GenAI in Mendix, or enterprise AI patterns, feel free to connect.

---

⭐ If you found this project useful, consider starring the repository!
