# IoT Lowcode · Vertical IoT Low-Code Platform

![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![JDK](https://img.shields.io/badge/JDK-17+-orange)
![SpringBoot](https://img.shields.io/badge/SpringBoot-3.5-brightgreen)
![Vue](https://img.shields.io/badge/Vue-3.5-42b883)

> A **vertical IoT low-code foundation** for small/medium healthcare & industrial IoT projects. SpringBoot 3 + Vue 3: thing models, TDengine time-series storage, alarm rules, low-code page builder — and **one-click export of standard SpringBoot + Vue business modules** that run independently of the platform.

📖 [中文文档](./README.md)

## ✨ Key Features

- **Thing model driven**: products with typed properties (int/float/bool/string/timestamp) & events; per-device credentials
- **Dual protocol access**: MQTT (consumes from EMQX, no self-built broker) + HTTP JSON reporting
- **Hot-reload parsing scripts** (JS/Groovy): raw hex payloads → normalized thing-model JSON, with CRC helpers
- **TDengine time series**: auto super-table per product, range queries, max/min/avg aggregation, CSV export, configurable retention
- **Visual alarm rules**: threshold / offline / event triggers; raised → acknowledged → cleared lifecycle; HTTP webhook to WeCom / DingTalk / any endpoint
- **IoT low-code designer**: form + list builders generate CRUD; preset time-series line / device-status pie / alarm-stats bar charts; publishing registers menus automatically
- **★ One-click source export**: exported code has **zero platform dependency** — plain MyBatis-Plus + Element Plus + axios
- **Built-in templates**: device ledger & alarm work-order
- Button-level RBAC + device-group data scoping, Docker Compose deployment

## 🚀 Quick Start

```bash
git clone https://github.com/wjianwei666/iot-lowcode.git && cd iot-lowcode

# 1. Middleware (MySQL / Redis / EMQX / TDengine)
cd deploy && cp .env.example .env && docker compose up -d

# 2. Backend (JDK 17+, Maven 3.8+)
cd iot-platform && mvn spring-boot:run -pl iot-admin

# 3. Frontend (Node 18+)
cd iot-web && npm install && npm run dev
```

Open `http://localhost:5173` — default account **admin / admin123**. API docs at `http://localhost:8080/doc.html`.

## ⚠️ Scope of the Open-Source Edition

Focused on a deliverable MVP loop. NOT included: multi-tenant SaaS, 3D digital twin / SCADA canvas, OTA, complex rule chains, Modbus/OPC-UA drivers, mobile apps, reporting engines. Some of these ship in V2 or as commercial services.

## 📌 Commercial Services

Industry template packs, private deployment, custom protocol development, training courses & annual support: **wjianwei666@outlook.com**

## 🤝 Contributing

Fork → feature branch → ensure `mvn package` & `npm run build` pass → open a PR. Use the issue templates for bugs and feature requests.

## 📄 License

[Apache License 2.0](./LICENSE) © IoT Lowcode
