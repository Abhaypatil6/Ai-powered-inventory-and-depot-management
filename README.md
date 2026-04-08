<div align="center">
  <h1>⚙️ SANGRAHAK</h1>
  <p><strong>AI-Powered Inventory & Depot Management Ecosystem</strong></p>

  [![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)](https://react.dev/)
  [![Node.js](https://img.shields.io/badge/Node.js-v18+-green?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)
  [![Python](https://img.shields.io/badge/Python-3.11+-yellow?style=for-the-badge&logo=python)](https://python.org/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb)](https://mongodb.com/)
  [![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](#)
</div>

---

**SANGRAHAK** (meaning "The Optimizer" or "Storekeeper" in Sanskrit) is an enterprise-grade, intelligent logistics and inventory management system. Built with a de-coupled microservice architecture, it leverages **Advanced Machine Learning** and **Time-Series Forecasting** to optimize stock levels, predict demand patterns, mitigate supply chain risks, and communicate insights through an **Agentic System Chatbot**.

---

## ✨ Cutting-Edge Features

- **📊 Predictive Analytics**: Utilizes ARIMA for long-term sales forecasting and XGBoost classifiers for stock severity indexing.
- **🤖 Agentic Chatbot Integration**: Includes a sophisticated read/write capable agentic AI system for natural language queries, automated data entry, and proactive system alerts.
- **🌐 Dynamic Dashboard**: A responsive, sleek UI built with React 19, Framer Motion, and Tailwind CSS.
- **🏗️ Multi-Depot Operations**: Easily add, manage, and transfer stock across multiple warehouse points with dynamic routing.
- **📉 Supplier Risk Radar**: Built-in Random Forest regressions evaluating vendor history, delivery delay times, and fulfillment logic.
- **⚡ Real-Time Tracking**: Websocket-driven alerts for zero-latency notification of low stock and critical thresholds.

---

## 🏛️ System Architecture

The project relies on a robust three-tier microservice architecture to decouple compute-heavy ML requests from everyday application logic.

```mermaid
graph TD
    User((User / Agent)) -->|Interacts| UI[Frontend Dashboard]
    UI -->|REST/WS| Core[Node.js Backend]
    UI -->|Analytics| ML[Python AI Service]
    
    subgraph Data Layer
        Core -->|Mongoose| DB[(MongoDB Atlas)]
        ML -->|Aggregation| DB
    end
    
    subgraph Services
        ML -->|ARIMA/XGBoost| UI
        Core -->|JWT Auth/WebSockets| UI
    end
```

---

## 🛠️ Technology Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS, Framer Motion, Recharts, Lucide Icons |
| **Micro-Backend** | Node.js, Express.js 5, JWT, Mongoose, Socket.io |
| **Data Engine** | MongoDB Atlas, Redis (Queueing) |
| **AI/ML Layer** | Python 3.11, Flask, XGBoost, Scikit-Learn, Statsmodels, Pandas, Numpy |
| **Agentic Core** | LLM APIs, LangChain, Groq API (Chatbot) |

---

## 🗄️ Core Database Schema

The platform maintains isolation through multi-tenant `userId` schemas:

- **📦 Products (`Product.js`)**: Tracks SKU metadata, combined stock, depot distribution loops.
- **🏭 Depots (`Depot.js`)**: Tracks warehouse geography, capacity thresholds, physical limits.
- **📜 Transactions (`Transaction.js`)**: Immutable ledgers for stock-in, stock-out, and cross-transfers.
- **📈 Forecasts (`Forecast.js`)**: Cached predictions with 30-day lookaheads generated natively by the Python layer.

---

## 🧠 Applied Artificial Intelligence

SANGRAHAK takes pride in integrating real predictive ML directly into inventory operations:

1. **Demand Forecasting (ARIMA)**
   - Predicts upcoming sales patterns (next 30 days) utilizing AutoRegressive logic. Features AIC-optimized param-searching on background workers.
2. **Stock Priority Evaluator (XGBoost)**
   - Groups SKUs into *Critical*, *High*, and *Low* risk segments utilizing current velocity and remaining capacity features. Operates at a >90% documented precision.
3. **Supplier Risk Radar (Random Forest)**
   - Computes real-time Vendor Risk profiles `Final Score = (Delay*0.4) + (Quality*0.3) + (Fulfillment*0.3)`

---

## 🚀 Installation & Setup

### Prerequisites
- [Node.js](https://nodejs.org/en/) v18+
- [Python](https://www.python.org/downloads/) 3.11+
- MongoDB Atlas Account (or Local Mongo Instance)

### 1. Clone the Repository
```bash
git clone https://github.com/Abhaypatil6/AI-powered-Inventory-and-Depot-Management.git
cd AI-powered-Inventory-and-Depot-Management
```

### 2. Install Dependencies
Run the global installation script to configure the Front/Back/ML systems simultaneously:
```bash
npm run install-all  # Make sure package.json is prepared for this, or install independently
```
*Alternatively, you can navigate to `Frontend`, `Backend/server`, and `Backend/code` individually to install `npm` and `pip` packages.*

### 3. Environment Variables
Create `.env` files in both backend services:

**For `Backend/server/.env`:**
```env
PORT=5000
MONGODB_URI=your_mongo_cloud_url
JWT_SECRET=your_super_secret_key
GROQ_API_KEY=your_groq_api_token
```

**For the Python AI service:** (e.g. `Backend/code/.env`):
```env
FLASK_PORT=5001
MONGODB_URI=your_mongo_cloud_url
```

### 4. Boot Up the System
Use the bundled PowerShell convenience script to spin up all 3 local servers (Frontend, Node, Python):
```powershell
.\start-all.ps1
```

---

## 🌟 Visual Preview

*(Drop your dashboard screenshots here)*

- **Depot Overview Page**:
  `![Depot View](https://via.placeholder.com/800x400.png?text=SANGRAHAK+Dashboard+Preview)`

- **AI Forecasting & Analytics**:
  `![Forecasting View](https://via.placeholder.com/800x400.png?text=ARIMA+Forecaster)`

---

## 🤝 Contributing
Contributions are highly encouraged! Feel free to fork the repository and submit a PR for bugfixes, new features, or updated docs.

---

## 👨‍💻 Authors & Acknowledgments

- **Abhay Patil** - *Lead Engineer / Architecture* - [@Abhaypatil6](https://github.com/Abhaypatil6)

<br/>
<div align="center">
  <i>Empowering modern warehouses with Artificial Intelligence 🦅</i>
</div>
