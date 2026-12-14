<div align="center">

# ⚡ Hey, I'm Samit ⚡

### Electrical Engineering | NIT Hamirpur

**Electrical engineer who writes code · Building from sensor to dashboard**

`Python` · `Kotlin` · `React` · `LoRa` · `ML`

</div>

## 🚀 About me

- 🎓 2nd year **Electrical Engineering** student at **NIT Hamirpur**
- 🤝 Member of the **Indian Society for Technical Education (ISTE)**
- 🛠️ Built a campus marketplace app and a smart safety helmet
- ☀️ Working on solar energy: how much power dust steals, and when cleaning pays off
- 🌱 Learning machine learning by building something real with it

```python
class Samit:
    branch  = "Electrical Engineering"
    college = "NIT Hamirpur"
    loves   = ["solar energy", "embedded systems", "apps", "machine learning"]

    def current_mission(self):
        return "Turn weather data into smarter solar panel cleaning"
```

## 🔆 [Solar Soiling & Cleaning Optimizer](https://github.com/Samit1802/solar-soiling)

> Dust on a panel quietly eats energy. Washing it costs money. **So when is the right day to clean?**

- 📉 Models soiling loss and rain wash-off using weather, PM10 dust and `pvlib`
- 💰 Weighs lost energy against cleaning cost, and checks for rain before advising a wash
- ⚙️ FastAPI backend with telemetry ingestion, SQLite storage and daily audits
- 📊 React dashboard with fleet status, forecasts and WhatsApp alerts
- 🧠 **In progress:** XGBoost model for 14-day soiling forecasts

```mermaid
flowchart LR
    A[🌦️ Weather + PM10] --> B[🔬 pvlib soiling model]
    B --> C[⚙️ FastAPI + SQLite]
    C --> D[📊 React dashboard]
    C --> E[📲 WhatsApp alerts]
```

## 🛒 NITH Thrift: campus marketplace

> One student's unused item is another's great find.

- 📱 Marketplace app built with **Kotlin**
- 🔁 Students buy and sell their items inside the campus

## ⛑️ SafeSphere: smart safety helmet

> A real-time, edge-to-cloud safety loop that works without cell towers or local Wi-Fi.

- 🔍 **Edge sensing:** the helmet's microcontroller polls its sensors, filters noise and detects threats on the device
- 📡 **Long-range link:** alerts and telemetry travel as compact binary packets over sub-GHz **LoRa**
- 🖥️ **Live monitoring:** a local gateway decodes the packets and updates an emergency dashboard

```mermaid
flowchart LR
    A[⛑️ Helmet sensors] --> B[🧠 Edge processing]
    B -->|LoRa| C[📶 Gateway]
    C --> D[🚨 Emergency dashboard]
```
