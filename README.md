
# IoT Lowcode · 垂直 IoT 低代码平台

![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![JDK](https://img.shields.io/badge/JDK-17+-orange)
![SpringBoot](https://img.shields.io/badge/SpringBoot-3.5-brightgreen)
![Vue](https://img.shields.io/badge/Vue-3.5-42b883)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed)
[![Gitee star](https://gitee.com/wjianwei666/iot-lowcode-springboot-vue/badge/star.svg?theme=dark)](https://gitee.com/wjianwei666/iot-lowcode-springboot-vue)
[![GitHub stars](https://img.shields.io/github/stars/wjianwei666/iot-lowcode-springboot-vue?style=social)](https://github.com/wjianwei666/iot-lowcode-springboot-vue)


> **一句话定位**：面向中小康养 / 工业物联网项目的**垂直 IoT 低代码底座**——SpringBoot 3 + Vue 3，物模型、TDengine 时序、告警规则、低代码页面搭建一条龙，并支持**一键导出标准业务源码**，脱离平台独立运行。

📖 [English README](./README.en.md)

---

## 🎬 演示

> 演示动图（Docker 一键启动 / 设备接入 / 低代码搭建 / 告警配置）将随 v0.2 设备接入与告警功能一同补充。

## ✨ 核心特性（只讲 IoT 垂直差异）

- **物模型驱动**：产品 → 属性 / 事件定义（int/float/bool/string/timestamp，单位、阈值备注），设备一机一密
- **双协议接入**：MQTT（对接 EMQX，平台做消费不自研 Broker）+ HTTP JSON 上报
- **私有协议解析脚本**：JS / Groovy 热更新，十六进制报文 → 标准物模型 JSON，内置 CRC 校验，无需重启
- **TDengine 时序存储**：按产品自动建超级表、时间范围查询、max/min/avg 聚合、CSV 导出、可配置保留天数
- **可视化告警**：属性阈值 / 设备离线 / 事件触发三类规则；产生 → 确认 → 清除生命周期；HTTP 回调对接企微/钉钉
- **IoT 低代码设计器**：表单 + 列表拖拽配置生成 CRUD，预置时序折线 / 设备状态饼图 / 告警统计柱状图，发布即注册菜单
- **★ 一键源码导出**：页面配置一键导出标准 SpringBoot + Vue3 业务模块，导出代码零平台依赖，交给任何团队可独立维护
- **内置业务模板**：设备台账、告警处置工单，开箱演示
- **按钮级权限 + 设备分组数据权限**，Docker 一键部署

## 🚀 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/wjianwei666/iot-lowcode.git && cd iot-lowcode

# 2. 启动中间件（MySQL / Redis / EMQX / TDengine）
cd deploy && cp .env.example .env && docker compose up -d

# 3. 启动后端（需 JDK 17+ / Maven 3.8+）
cd iot-platform && mvn spring-boot:run -pl iot-admin

# 4. 启动前端（需 Node 18+）
cd iot-web && npm install && npm run dev
```

访问 `http://localhost:5173`，默认账号 **admin / admin123**；接口文档 `http://localhost:8080/doc.html`。

> 📦 全容器化一键启动（应用镜像版）在路线图中，见 [Roadmap](#-roadmap)。

## 🏗 架构总览

```mermaid
flowchart LR
    D[设备] -->|MQTT| E[EMQX]
    D -->|HTTP| G[接入网关<br/>一机一密认证]
    E --> G
    G --> P[脚本解析引擎]
    P --> T[(TDengine<br/>时序存储)]
    P --> A[告警规则引擎]
    P --> F[数据转发]
    A -->|HTTP 回调| N[企微/钉钉]
    LC[低代码设计器] -->|运行时| B[(MySQL 业务库)]
    LC -->|一键导出| C[标准 SpringBoot+Vue 源码]
```

**模块结构**（Maven 多模块，模块化单体）：

| 模块 | 职责 |
|---|---|
| `iot-admin` | 启动聚合 + Knife4j |
| `iot-system` | 用户 / 角色 / 菜单 / 日志 + Sa-Token |
| `iot-device` | 产品 / 物模型 / 设备 / 分组 |
| `iot-access` | MQTT 消费 / HTTP 接入 / 脚本解析 |
| `iot-tsdb` | TDengine 读写 / 聚合 / 导出 |
| `iot-alarm` | 告警模板 / 规则 / 生命周期 / 通知 |
| `iot-lowcode` | 设计器配置 / 运行时 / 代码生成器 |
| `iot-biz` | 内置模板：设备台账 / 告警工单 |
| `iot-forward` | HTTP / MQTT 转发 |

技术栈：SpringBoot 3 · MyBatis-Plus · Sa-Token · MySQL 8 · Redis · TDengine 3 · EMQX 5 · Vue 3 · Element Plus · ECharts

## ⚠️ 已知限制（开源版边界）

开源版聚焦**可交付的 MVP 闭环**，以下能力**不在**开源范围内：

- ❌ 多租户 SaaS 隔离（开源版为单实例私有化交付）
- ❌ 3D 数字孪生、组态拖拽画布、地图点位渲染
- ❌ OTA 固件升级、复杂远程指令下发
- ❌ 复杂可视化规则链（多节点循环 / 分支 / 多设备联动）
- ❌ Modbus / OPC-UA 驱动、边缘网关对接
- ❌ 移动端 APP、复杂报表引擎 / 打印模板

以上部分能力会以 **V2 版本**或**商业服务**形式提供。

## 📌 商业服务

开源版本仅包含基础 MVP。如果你需要：

- 预制行业模板（医疗康养 / 工业设备场景组件包）
- 私有化部署与实施
- 项目定制开发（私有协议对接、网关开发、时序性能优化）
- 配套实战课程与年度技术支持

欢迎联系：**wjianwei666@outlook.com**（注明来意，24 小时内回复）

## 🗺 Roadmap

| 版本 | 内容 | 状态 |
|---|---|---|
| v0.1 (M0) | 工程骨架 + 权限底座 + 中间件环境 | ✅ 已完成 |
| v0.2 (M1-M2) | 物模型 / 设备管理 / MQTT+HTTP 接入 / 脚本解析 / 入库 | 🔨 开发中 |
| v0.3 (M3-M4) | 时序查询导出 + 告警引擎与告警中心 | 📅 计划 |
| v0.4 (M5-M6) | 低代码设计器 + 一键源码导出 | 📅 计划 |
| v0.5 (M7-M8) | 业务模板 + 数据转发 + 全容器化部署 | 📅 计划 |

## ❓ FAQ

**Q：和 ThingsBoard / IoTDB 等平台有什么区别？**
A：本项目不做通用大而全平台，面向中小项目快速交付：物模型+时序+告警+低代码+**源码导出**。你可以把搭好的业务页面导出成标准代码交给客户自维护，这是核心差异。

**Q：可以用于商业项目吗？**
A：Apache-2.0 协议，允许二次修改与商用，请保留 LICENSE 声明。

**Q：生产可用吗？**
A：MVP 定位为项目交付底座与教学案例，建议先在测试环境验证；生产部署请关注后续版本的高可用方案。

## 🤝 参与贡献

1. Fork 本仓库并创建特性分支：`feature/xxx`
2. 提交前确保 `mvn package` 与 `npm run build` 通过
3. 发起 Pull Request，说明改动动机与测试方式
4. Bug 反馈与功能建议请使用 [Issue 模板](.github/ISSUE_TEMPLATE)，回复会尽快处理

## 📄 License

[Apache License 2.0](./LICENSE) © IoT Lowcode
