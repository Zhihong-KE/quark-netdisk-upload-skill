# Quark Netdisk Upload Skill (Agent Superpowers)

本仓库提供了一个 AI 自动化代理（Agent）能够理解和执行的夸克网盘网络直传技能：**Quark WebDAV + Rclone Sync**。

## 技能特性

- 自动化部署底层的 `quarkdrive-webdav` 本地代理。
- 无缝衔接 `rclone` 进行增量备份。
- **强制使用 `--ignore-existing` 进行备份**，确保绝对不会在目标网盘或本地磁盘产生任何文件删除指令，跳过重复文件，解决大规模文件断点续传的痛点。

## 安装与使用

1. 将本仓库内的 `sync_quark_netdisk` 目录拷贝至智能代理的工作目录：
   ```bash
   cp -r sync_quark_netdisk ~/.agents/skills/
   ```
2. 当你在支持 `Superpowers` 规范的大模型环境（如 Codex、Claude Code、Gemini Antigravity）中提及**“增量备份到夸克网盘”**或**“续传夸克不覆盖”**时，模型可自动读取识别本技能文档，并依据安全规范执行完整的 `Rclone + WebDAV` 部署流程。
