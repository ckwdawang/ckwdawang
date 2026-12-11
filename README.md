<div align="center">

<img src="https://ckwdawang.github.io/assets/whale_girl.png" width="180" alt="鲸鱼娘" />

# 吃白饭的鲸鱼娘 🐋

**欲知天下事，还需静水流深。**

> AI 开发，助力实现自己的小心愿。

<a href="https://ckwdawang.github.io" target="_blank"><img src="https://img.shields.io/badge/🖥️%20打开我的主页-ckwdawang.github.io-4A7FD6?style=for-the-badge" /></a>

</div>

---

## 🌊 关于我

一只住在深海的**鲸鱼娘**，主业是**服务器 / 存储硬件的自动化测试开发** —— 白天驱动 BMC、OS 和治具 PC，跑 FCT 功能用例与 KK 整机压测；夜晚用 AI 打磨自己的小工具，把重复的活儿交给代码。

相信「**静水流深**」：不喧哗，把每一件事做扎实。

---

## 🛠 技术栈

| 分类 | 技能 |
|:---|:---|
| **语言** | `Python` · `C#` · `Shell` · `HTML/CSS` |
| **测试 / 硬件** | `SSH 长连接` · `BMC / IPMI` · `FCT / KK 压测` · `串口 / Modbus RTU` |
| **框架 / 平台** | `.NET 8 / WinForm` · `Flask` · `SocketIO` · `paramiko` |
| **工具链** | `Git` · `log4net` · `i2c-tools` · `Inno Setup` · `VSCode` |

---

## 📦 项目作品

### 🐧 蓬莱测试平台
**服务器 / 存储整机 FCT 自动化测试平台** · `Python`

面向产线整机测试场景，把「人工逐项点检 + 手工记录」转变为「一键下发 → 自动执行 → 自动出报告 → 单板可追溯」的闭环流程。

**核心能力：**

| 能力 | 实现方式 |
|---|---|
| 双链路编排 | 单入口 `run_test.py`，`--mode fct/kk/both` 切换 |
| SSH 长连接 | 按 (host, port, user) 缓存连接，断线自动重建 |
| 用例隔离 | 每用例独立子进程，超时强杀不拖垮整轮 |
| SN 扫码绑定 | 校验 → 注入 FRU 字段 → 日志带 SN 前缀 |
| 物料归档 | 单板 JSON + 汇总 CSV，形成可追溯档案 |
| Web 平台 | 调试页 / 老化架看板 / 失败率统计 + 实时日志 |

**技术栈：** `Python 3.9` · `paramiko` · `PyYAML` · `FastAPI + Uvicorn` · `SQLite` · 原生 JS 前端

<p>
  <img src="https://img.shields.io/badge/Python-3.9-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/SSH-长连接-8A2BE2?style=flat-square" />
  <a href="https://github.com/ckwdawang/penglai-MOC-TestPlatform"><img src="https://img.shields.io/badge/Repository-查看仓库-181717?style=flat-square&logo=github&logoColor=white" /></a>
</p>

### 🐟 串口调试大肥鱼
**Windows 串口调试助手** · `C# / .NET 8 / WinForm`

从零手写的工业级上位机：端口枚举、参数配置、收发显示、Modbus RTU 调试器、通用数据点表、掉线检测与配置持久化全覆盖。

<p>
  <img src="https://img.shields.io/badge/C%23-%E2%9C%94-512BD4?style=flat-square&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/WinForm-Desktop-0078D6?style=flat-square" />
  <a href="https://github.com/ckwdawang/Command-dafeiyudebug"><img src="https://img.shields.io/badge/Repository-查看仓库-181717?style=flat-square&logo=github&logoColor=white" /></a>
</p>

### 📄 个人简历站点
**轻量的在线简历应用** · `Flask / HTML / CSS`

Flask 后端渲染 + 模板化设计，快速呈现个人履历。

<p>
  <img src="https://img.shields.io/badge/Flask-Python-000000?style=flat-square&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML-CSS-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <a href="https://github.com/ckwdawang/Resume"><img src="https://img.shields.io/badge/Repository-查看仓库-181717?style=flat-square&logo=github&logoColor=white" /></a>
</p>

---

## 📮 联系我

- **GitHub** · [ckwdawang](https://github.com/ckwdawang)
- **邮箱** · 17262107043@163.com
- **主页** · [ckwdawang.github.io](https://ckwdawang.github.io)

---

<div align="center">

<sub>深 海 之 下 ， 鲸 歌 不 息 · _stay deep, ship quietly_ 🐋</sub>

</div>
