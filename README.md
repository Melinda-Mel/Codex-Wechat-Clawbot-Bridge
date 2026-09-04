# Codex WeChat ClawBot Bridge

一个让 Codex 协助配置、验证和优化本机微信 ClawBot → OpenClaw → Codex 工作流的 Skill。

## 安装

将 `wechat-clawbot-codex` 文件夹复制到本机 Codex Skills 目录：

```text
~/.codex/skills/wechat-clawbot-codex/
```

重启 Codex，或在新的对话中调用 `wechat-clawbot-codex`。

## 能做什么

- 检查微信 ClawBot、OpenClaw 和 Codex 的连接状态
- 配置或优化本机 Codex 后台执行
- 验证微信消息实际回传，而非只检查任务日志
- 排查慢响应、只读沙箱和临时工作区问题

## 安全边界

- 默认仅使用本机回环地址，不自动开放公网、局域网或端口转发。
- 不在说明、日志或提示词中记录 API Key、令牌或其他密钥。
- 文件写入任务使用受限工作区；项目任务应在独立工作区中执行。

## 前提

需要已安装并配置：

- OpenClaw
- 腾讯微信 OpenClaw 插件
- 已单独登录的 Codex CLI
- 一个可用的对话模型提供商

## License

MIT
