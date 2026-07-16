# dnb-specialist-agent
The agent structure is grouped to support scalability and work together in a complete, interconnected manner.
# D&B Specialist Agent: B2B Data Intelligence System

[![Brand](https://img.shields.io/badge/Brand-D&B_Thailand-005172?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Development-3094b4?style=flat-square)](#)
[![Framework](https://img.shields.io/badge/Framework-Eve_Agent-333333?style=flat-square)](#)

## 📌 Project Overview
[cite_start]**D&B Specialist Agent** is an intelligent agent system designed to enhance the service delivery of **Dun & Bradstreet Thailand (D&B Thailand)**, a key local node of a leading global provider of data and analytics for business decision-making. [cite: 59]

[cite_start]This project aims to transform traditional data services. It becomes a **B2B Data Intelligence Agent** specializing in software development (SaaS) and insurance risk management, with the primary goal of transforming raw commercial data into actionable insights through the proprietary D-U-N-S® Numbering system. [cite: 60]

---

## 🧬 Core Architecture: The "Triple Three of Cycle"
The system is driven by a structure of three interconnected sub-agents working together as a complete gears dynamics to ensure maximum system stability:

1. **Specifier Agent (Compounds & Contents):** Responsible for detecting and filtering initial "variables," analyzing deep customer requirements to differentiate between Software Development and Insurance Risk services.
2. **Focuser Agent (Compositions):**
Controls the overall structure of project delivery, maintains data consistency, and manages disputes. (Controversial) To find a balance in risk planning.
3. **Rememberer Agent (Remember - Controversy & Continue):**
The learning database system remembers past mistakes and lessons learned to refine decision-making standards and prevent recurrence.

---

## ⚙️ Key Cognitive Mechanisms
* **Criticism Lens:** The agent is programmed to analyze situations from a "two-sided" perspective, using careful listening and evaluation to distinguish risk from facts, reduce bias, and create transparency in decision-making.
* **Complete Gears Dynamics:** Each sub-agent does not work in isolation but is designed to transmit driving forces to one another. Leveraging the potential of each component to continuously support the overall project.

---

## 🎯 Target Audiences & Business Value
[cite_start]The system is developed to meet the needs of the corporate target audience (Niche B2B) [cite: 64] as follows:
* [cite_start]**Finance & Risk Officers:** Verify creditworthiness and reduce financial risk [cite: 66]
* [cite_start]**Sales & Marketing Strategists:** Analyze B2B data with high purchase potential to stimulate sales growth [cite: 67]
* [cite_start]**Supply Chain Managers:** Manage risk, protect the brand, and prevent business disruption [cite: 68]

---

## 📂 Repository Structure

```text
dnb-specialist-agent/
├── agent.ts # Main file defining Core Agent (Model, Core Config)
├── instructions.md # System Prompt And the basic rules of agents:
├── skills/ # Business-specific knowledge base
│ ├── software-suite.md # Software Development & SaaS skills
│ └── insurance-risk.md # Risk Mitigation & Insurance skills
├── tools/ # Data connection and processing tools
│ ├── query-duns.ts # Corporate data retrieval system via D-U-N-S® Number
│ └── risk-calculator.ts # In-depth risk assessment system
├── sub-agents/ # Sub-agents according to the Triple Three architecture
│ ├── specifier/ # Agent: Specify variable
│ ├── focuser/ # Agent: Focuser Focus on components and coordinate.
│ └── rememberer/ # Agent: Remember and learn from mistakes.
└── evals/ # System performance test cases.
└── business-check.test.ts
