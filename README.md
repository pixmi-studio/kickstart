<div align="center">

# 🚀 KICKSTART

> **Zero to Hero in 60 Seconds.**
> 你的下一台电脑，只需一行命令即可进入「人机共生」的终极开发模式。

</div>

---

Stop wasting hours setting up a new machine. `kickstart` is a ridiculously fast, highly opinionated bootstrap script that prepares your Linux/WSL environment for modern, AI-driven development. 

为什么叫 **Kickstart**？因为启动新机器不应该像搬家一样痛苦。它应该像发动越野摩托车一样——**一脚踹下去，引擎就轰鸣起来**。

## ✨ 引擎盖下有什么？ (What's inside?)

- 🐚 **Zsh & Oh-My-Zsh**: 终端基建，自带神级补全和高亮插件。
- 🐍 **uv 工具链**: 极速 Python 包管理器（Rust 编写，快到飞起）。
- 🟩 **Node.js (NVM)**: 自动锁定并配置最新的 LTS 版本环境。
- 🤖 **AI 结对编程全家桶**:
  - `@google/gemini-cli`
  - `@anthropic-ai/claude-code`
- 🧩 **Gemini CLI 核心扩展自动装配**:
  - `context7`（超强文档与上下文外挂）
  - `conductor`（系统级任务编排）
  - `chrome-devtools-mcp`（浏览器自动化与调试控制）
- 🌐 **Google Chrome**: 可选交互安装，为 Playwright/Puppeteer 等测试工具铺路。

## 🚀 一键点火 (One-Line Install)

在一台崭新的机器上打开终端，复制下面这行魔法代码，按下回车，然后去泡杯咖啡：

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/pixmi-studio/kickstart/main/kickstart)"
```

> **⚠️ 注意事项:** 
> - 请确保你的网络能够正常访问 GitHub Raw 链接。
> - 脚本在安装 Chrome 时会进行交互式询问，需要你输入 `Y/n`。

## 🛠️ 后续扩展 (Future Proof)

当前版本是一个**纯净的单文件脚本**。
如果你未来想要管理个人的 `dotfiles` (例如 `.vimrc` 或 `.tmux.conf`)，你可以随时向这个仓库里塞配置文件，稍微修改一下 `kickstart` 脚本让它在执行时把仓库 clone 下来做软链接即可！

---
*Built for the next generation of engineers.*
