# 智能医疗机器人 · Smart Medical Robot

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![ESP32-S3](https://img.shields.io/badge/Hardware-ESP32--S3--BOX--3%20%2B%20STM32-E7352C)](#核心模块与技术亮点)
[![MCP](https://img.shields.io/badge/Protocol-FastMCP%20%2F%20MCP-0A66C2)](#核心模块与技术亮点)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

面向独居老人居家照护场景的 **AI 语音交互 + 嵌入式感知 + 家属端协同**系统（基于 `ESP32-S3-BOX-3`、mmWave 毫米波雷达、STM32 扩展节点与小智语音生态），实现定时用药提醒、人体存在播报门控、多级安全告警闭环、家属 Web 端协同及语音红外家电控制。

> **开源状态说明**：本项目正在进行软件著作权申报，为配合知识产权保护要求，完整业务源码暂存于私有仓库；本公开仓库展示系统架构、模块设计与技术指标说明，待软著受理后开放完整脱敏源码。面试交流如需查看具体模块代码或运行演示，欢迎直接联系作者。

## 系统架构

```mermaid
flowchart LR
    family["家属浏览器"] -->|"HTTPS /family/"| edge["反向代理 (Nginx / Caddy)"]
    phone["穿戴健康导出"] -->|"认证上传"| edge
    edge -->|"回环 :8080"| web["family-web 家属端"]

    box["ESP32-S3-BOX-3 + mmWave 雷达"] <-->|"语音 · 存在状态 · 主动播报"| voice["小智语音服务"]
    stm32["STM32 传感器扩展节点"] <-->|"UART 二进制帧 (CRC16)"| box
    web <-->|"鉴权内部 API"| care["care-service 照护服务"]
    voice -->|"照护 MCP"| care
    care -->|"设备状态 · 门控播报"| voice
    care -->|"通知与分级告警"| notify["企业微信 / 语音外呼(可插拔)"]

    care -->|"任务 · 告警 · 历史可见性"| db[("照护 SQLite")]
    care -->|"穿戴睡眠/心率/步数"| health[("穿戴 SQLite")]
    voice -->|"家电 MCP"| tuya["tuya-ac-mcp"]
    tuya <-->|"OpenAPI"| cloud["涂鸦云"]
    cloud --> ir["Wi-Fi 红外遥控器"]
    ir -->|"红外指令"| device["空调及已配对家电"]
```

完整矢量架构图参见 [docs/architecture.svg](docs/architecture.svg)。

## 核心模块与技术亮点

| 模块 | 技术栈 | 核心设计 |
| --- | --- | --- |
| **照护核心服务 (`care-service`)** | Python / SQLite / MCP | 用药与饮水定时调度、基于人体存在状态的播报门控（无人入队、转有人即播、夜间静默）、异常静止/夜间离床/防诈关键词检测与分级告警升级、穿戴睡眠/心率/步数聚合 |
| **家属协同 Web 端 (`family-web`)** | Python / HTML+JS | 面向家属的轻量级看板：设备在线与雷达存在状态概览、告警确认闭环、照护日历、定时提醒配置、语音/文字远程留言与对话历史管理 |
| **ESP32-S3 雷达感知固件** | C++ / ESP-IDF | 在 `ESP32-S3-BOX-3` 上接入 mmWave 毫米波人体存在雷达（GPIO 中断/采样去抖），扩展设备协议实时上报存在状态以驱动服务端播报门控 |
| **STM32 传感器扩展协议** | C / UART / CRC16 | 设计轻量级二进制帧格式、CRC16-CCITT 校验、ACK/重传状态机与 Python 离线仿真测试台，便于挂接温湿度、SOS 物理按键等外设 |
| **家电控制 MCP 服务 (`tuya-ac-mcp`)** | Python / FastMCP | 将涂鸦云红外遥控 OpenAPI 封装为标准化 MCP Tool（开关机、温度/模式/风速调节、设备注册表与错误码映射），由语音大模型直接调用 |
| **消息推送与回退通道 (`xpush`)** | Python | 支持照护日报定时推送与多通道告警回退，保障关键事件不漏报 |

## 工程化与测试覆盖

- **离线可测性**：核心服务端、家属 Web 端、MCP 工具服务均配备基于临时 SQLite 与本地回环 Mock 接口的自动化单元测试与自测脚本，无需依赖外部公网即可完成回归验证。
- **隐私与安全隔离**：生产配置、鉴权令牌、设备标识与健康数据严格通过配置文件与环境变量隔离，网关层支持 HTTPS 与内部回环鉴权。

## 免责说明

本项目用于居家辅助照护与技术研究；紧急医疗求助请务必保留独立电话与人工渠道。
