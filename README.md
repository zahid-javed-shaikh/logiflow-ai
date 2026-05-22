# 🚚 LogiFlow AI — Microsoft 365 Copilot Agent for Logistics

> An intelligent Copilot Studio agent that automates day-to-day logistics operations — shipment tracking, delivery scheduling, inventory alerts, and customer notifications — directly inside Microsoft Teams, Outlook, and the M365 Copilot chat surface.

[![Built with Copilot Studio](https://img.shields.io/badge/Built%20with-Copilot%20Studio-742774?logo=microsoft)](https://www.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-studio)
[![Power Automate](https://img.shields.io/badge/Power-Automate-0066FF?logo=microsoftpowerautomate)](https://make.powerautomate.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 🎯 Problem It Solves

Logistics teams waste hours every day on repetitive queries: *"Where is shipment #SH-9821?"*, *"Is driver Raj available tomorrow?"*, *"Did the Mumbai warehouse re-stock?"*. LogiFlow AI puts a conversational layer over your existing systems (SAP, Dynamics 365, custom WMS, Excel registers) so any team member can get answers in seconds — no logging in, no clicking through dashboards.

## ✨ Key Capabilities

| Capability | What It Does | Trigger Example |
|---|---|---|
| 📦 **Shipment Tracking** | Returns live status, ETA, and last known location | *"Track shipment SH-9821"* |
| 📅 **Delivery Scheduling** | Books pickup/delivery slots based on driver + vehicle availability | *"Schedule pickup from Pune warehouse on Friday 10 AM"* |
| 📊 **Inventory Alerts** | Checks stock levels and auto-creates reorder requests | *"What's the diesel stock at depot 4?"* |
| 🧾 **Invoice / PoD Generation** | Generates Proof-of-Delivery and invoices via Power Automate | *"Generate PoD for order #ORD-4421"* |
| 🚛 **Fleet Queries** | Reports driver/vehicle availability, route status | *"Which trucks are free tomorrow in Mumbai?"* |
| 📧 **Auto Notifications** | Sends customer email/Teams updates on every status change | Triggered automatically on shipment status update |

## 🏗️ Architecture

```
┌────────────────────┐      ┌──────────────────────┐     ┌─────────────────────┐
│  User in Teams /   │ ───▶ │   Copilot Studio     │ ──▶ │   Power Automate    │
│  Outlook / M365    │      │   (LogiFlow Agent)   │     │   (Cloud Flows)     │
└────────────────────┘      └──────────────────────┘     └──────────┬──────────┘
                                                                    │
                            ┌───────────────────────────────────────┼─────────────┐
                            ▼                                       ▼             ▼
                   ┌────────────────┐                       ┌─────────────┐  ┌──────────┐
                   │  Dataverse /   │                       │   SAP /     │  │  Excel / │
                   │  SharePoint    │                       │  Dynamics   │  │ SQL DB   │
                   └────────────────┘                       └─────────────┘  └──────────┘
```

## 📂 Repository Structure

```
logiflow-ai/
├── copilot-studio/         # Exported agent solutions (.zip), topic YAMLs
├── power-automate/         # Flow definitions (JSON)
├── schemas/                # Dataverse table schemas, JSON contracts
├── docs/                   # Setup guides, screenshots, demo GIFs
├── scripts/                # Helper scripts (data seeding, deployment)
├── assets/                 # Logos, icons, banner images
└── .github/workflows/      # CI for solution validation
```

## 🚀 Quick Start

> **Prerequisites:** Microsoft 365 tenant with Copilot Studio license, Power Platform environment, basic Power Automate permissions.

1. **Clone this repo**
   ```bash
   git clone https://github.com/<your-username>/logiflow-ai.git
   cd logiflow-ai
   ```

2. **Import the Copilot Studio solution** — see [docs/setup-copilot-studio.md](docs/setup-copilot-studio.md)

3. **Import Power Automate flows** — see [docs/setup-power-automate.md](docs/setup-power-automate.md)

4. **Connect your data sources** (Dataverse / SAP / Excel) — see [docs/data-sources.md](docs/data-sources.md)

5. **Publish to Teams / M365 Copilot** — see [docs/publish-and-test.md](docs/publish-and-test.md)

## 🔗 Connecting Copilot Studio to GitHub

Copilot Studio supports **source-controlled agent development** through Power Platform's "Pipelines" and Git integration. Setup steps live in [docs/github-integration.md](docs/github-integration.md).

The short version:
1. Enable Git integration in your Power Platform environment (Admin Center → Environment → Source control)
2. Connect it to this GitHub repo (`copilot-studio/` folder)
3. Every agent change in Copilot Studio commits a YAML/JSON change here for review

## 🧪 Demo

![LogiFlow demo](assets/demo.gif)

*A logistics dispatcher asks "track SH-9821" inside Teams — agent returns live status, ETA, and offers to notify the customer.*

## 🛣️ Roadmap

- [x] Shipment tracking topic
- [x] Inventory query topic
- [x] Delivery scheduling flow
- [ ] WhatsApp Business channel integration
- [ ] Predictive ETA using Azure ML
- [ ] Multi-language support (Hindi, Marathi, Tamil)
- [ ] IoT integration for live vehicle telemetry

## 🤝 Contributing

Pull requests welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## 📄 License

MIT — see [LICENSE](LICENSE)

## 👤 Author

Built by **[Your Name]** — connect on [LinkedIn](https://linkedin.com/in/yourprofile)

---

⭐ *If this project helped you, please star the repo!*
