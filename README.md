<div align="center">

# 你好，我是 zhiliaooo 👋

**把 AI 带进工业自动化 —— 让 PLC 编程与 HMI 组态变成一场自然语言对话**

[![itpeasy](https://img.shields.io/badge/itpeasy-AI--native%20HMI%20design-2563eb?style=flat-square)](https://github.com/zhiliaooo/itpeasy)
[![IFAEasy](https://img.shields.io/badge/IFAEasy-PLC%20ST%20toolchain-7c3aed?style=flat-square)](https://github.com/zhiliaooo/IFAEasy)
[![blog](https://img.shields.io/badge/blog-AI%20%2B%20PLC%20notes-059669?style=flat-square)](https://github.com/zhiliaooo/blog)

</div>

---

## 🚀 开源项目

### [itpeasy](https://github.com/zhiliaooo/itpeasy) · AI 原生 HMI 设计引擎

> **AI-native industrial HMI design & `.hmiproj` engineering MCP engine for Inovance InoTouchPad (ITP).**

面向 **汇川 InoTouchPad (ITP)** 的 AI 原生 HMI 设计与工程生成引擎，集 **MCP Server + Agent Skill + 离线 `.hmiproj` 后端 + Windows 桌面桥** 于一体，纯 Python 标准库实现。

在 Cursor / Claude Code / Claude Desktop / OpenCode / Antigravity 等任意支持 MCP 的 AI 客户端里，用自然语言画屏、改工程、导入设计稿，并完成隐形编译与截屏验收。

`Python` · `MCP` · `Agent Skill` · `HMI` · `Inovance ITP`

---

### [IFAEasy](https://github.com/zhiliaooo/IFAEasy) · PLC ST 工具链

> **IFAEasy MCP server for Inovance iFA Evolution — PLC ST export, edit, apply & compile verification.**

面向 **汇川 iFA Evolution** 的 MCP 服务器：把「**导出原生 ST → 本地修改 → 写回工程 → 编译校验**」做成可直接被 AI 调用的工具链。

- **原生 ST 往返**：声明区与实现区分离（`.decl.st` / `.st`），与编辑器内容 1:1
- **失败可回滚**：写回前本地校验 + 工程漂移检测，编译报错或保存失败自动回滚，绝不保存半成品
- **内置 Skill**：`ifaeasy-st` 告诉 AI 什么场景用复合工具、什么场景用基础工具

`Python` · `MCP` · `PLC` · `Structured Text` · `Inovance iFA Evolution`

---

## 📝 最近的 Blog

- `2026-12-25` · [为什么我坚持把 PLC 程序投影成纯文本，再交给 AI](https://github.com/zhiliaooo/blog/blob/main/posts/%E5%85%B3%E4%BA%8EAI%E5%86%99PLC%E7%9A%84%E4%B8%80%E7%82%B9%E6%83%B3%E6%B3%95.md)

更多随笔与工程思考见 👉 [zhiliaooo/blog](https://github.com/zhiliaooo/blog)

---

## 🧰 技术栈

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-6E56CF)
![Inovance](https://img.shields.io/badge/Inovance-iFA%20Evolution%20%7C%20InoTouchPad-0078D4)

---

<div align="center">

项目还在打磨，目前也只有我个人在用，很多方面肯定还有没发现的 bug，还请大家多多包涵 🙏

欢迎 Star ⭐、Issue、PR，也欢迎各种建议、吐槽和指正

</div>

<!--
新增项目模板（复制下面这段，追加到「开源项目」末尾即可）：

### [项目名](https://github.com/zhiliaooo/项目名) · 一句话定位

> **English tagline.**

一两句话介绍项目解决什么问题、怎么用。

- 亮点 1
- 亮点 2

`标签` · `标签`

---
-->
