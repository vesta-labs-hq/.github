# Vesta Labs HQ 🏨

**An event orchestration and guest engagement platform for modern resorts.**

Vesta explores how resorts can drive on-property revenue and loyalty by helping guests discover the right experiences at the right time, while giving resort teams a centralized engine for scheduling, targeted offers, and feedback.

---

## 📖 The Origin Story

Vesta started with a simple observation during a family stay at a resort in Yercaud, TN, India.

The resort offered fantastic experiences—trekking, magic shows, and coffee plantation walks. However, the discovery mechanism was broken. **Printed itineraries in the rooms were static, and keeping the entire resort staff perfectly synced on real-time schedule changes was nearly impossible.** 

Because dynamic updates couldn't reach the front desk instantly, the reception became an unintentional information bottleneck. Guests missed out on experiences, and the resort lost out on secondary revenue and engagement.

This raised a broader question: *Can technology make resort experiences frictionless to discover, while giving management a system to orchestrate events and push context-aware offers?*

---

## 📊 The Business Value

Vesta replaces fragmented communication with a synchronized digital ecosystem.

| Operational Area | The Legacy Way | The Vesta Way |
| :--- | :--- | :--- |
| **Activity Discovery** | Static printed flyers. Real-time schedule changes struggle to reach the front desk instantly, creating a communication bottleneck. | Live digital itineraries accessed instantly via QR code. Guests browse the single source of truth and RSVP from their phones. |
| **Communication** | Relying on physical signage or manual room calls. Weather delays cause confusion and missed events. | Automated push notifications (via PWA) instantly alert RSVPs about schedule changes or venue shifts. |
| **Upselling & Offers** | Generic mass-marketing emails post-checkout, or passive brochures in the lobby. | Context-aware, targeted offers (e.g., sending a 15% Spa discount to a guest who just finished a 3-hour trek). |

---

## 🔬 From Problem to Product

Vesta is engineered with a strict spec-driven development lifecycle. We prioritize design thinking and architectural planning before writing code:

Observation
    ↓
Problem Definition
    ↓
High-Level Design (HLD)
    ↓
Low-Level API Contracts (LLD)
    ↓
MVP Execution

*The reasoning, wireframes, and architectural decisions behind this flow are fully documented in [`vesta-blueprint`](https://github.com/vesta-labs-hq/vesta-blueprint).*

---

## 🏗️ The Ecosystem

| Repository | Purpose |
| :--- | :--- |
| 🧠 **[vesta-blueprint](https://github.com/vesta-labs-hq/vesta-blueprint)** | The brain of the project: Product discovery, UX wireframes, HLD, LLD, and ADRs. |
| 📱 **[vesta-guest-pwa](https://github.com/vesta-labs-hq/vesta-guest-pwa)** | The React-based Progressive Web App for resort guests. |
| 🏢 **[vesta-admin-dashboard](https://github.com/vesta-labs-hq/vesta-admin-dashboard)** | The React-based internal portal for resort operations. |
| ⚙️ **[vesta-core-api](https://github.com/vesta-labs-hq/vesta-core-api)** | The Spring Boot API driving the core business logic. |
| 🐳 **[vesta-infra](https://github.com/vesta-labs-hq/vesta-infra)** | Docker Compose and DB scripts for local deployment. |

---

## 🛠️ Technology Stack

**Frontend:** React · TypeScript  
**Backend:** Java 21 · Spring Boot 3  
**Architecture:** Hexagonal Architecture (Ports and Adapters)  
**Data & Events:** PostgreSQL · Apache Kafka  
**Infrastructure:** Docker 

---
*An open-source portfolio project architected by [@Sharath7396](https://github.com/Sharath7396).*
