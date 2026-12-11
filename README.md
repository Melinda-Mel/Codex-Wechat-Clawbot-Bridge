<div align="center">

🌐 **简体中文** · [English](./README.en.md)

# WeChat ClawBot × Codex
### 微信 ClawBot Codex Bridge

**在微信里发一句话，让本机的 Codex 真正把活干完**
**Send a WeChat message. Your local Codex actually does the work — and the result comes back.**

**ClawBot** → **OpenClaw** → **对话模型** → **Codex CLI** → **微信回传**

[![Codex Skill](https://img.shields.io/badge/Codex-skill-111111?style=flat-square&logo=openai&logoColor=white)](./SKILL.md)
[![WeChat](https://img.shields.io/badge/WeChat-ClawBot-07C160?style=flat-square&logo=wechat&logoColor=white)](#requirements)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-gateway-D96B43?style=flat-square)](#requirements)
[![Loopback Only](https://img.shields.io/badge/network-loopback%20only-9B3B48?style=flat-square)](#security)
[![MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**「任务退出码是 0」不等于「消息已经送到你微信里」。**<br>
这条链路有四段：微信 ClawBot、OpenClaw 网关、对话模型、Codex CLI。任何一段断了，表现都可能是「微信那头一直显示正在输入」，而日志里一切正常。<br>
这个 Skill 只做一件事：**帮你把四段真的连通、真的验证、真的排障**——从配置到 `workspace-write` 沙箱，到「为什么这么慢」的三段归因。

[为什么需要它](#why) · [核心能力](#features) · [30 秒安装](#quick-start) · [工作原理](#how-it-works) · [安全边界](#security)

<sub>只走本机回环地址 · 不开放公网 / 局域网 / 端口转发 · 不记录任何 API Key</sub>

</div>

---

> **EN** — This is a Codex skill for the local workflow WeChat ClawBot → OpenClaw → conversation model → Codex CLI → WeChat. It configures, verifies, and debugs the chain: proving delivery by an actual message in WeChat rather than a task exit code, running file-writing jobs under a `workspace-write` sandbox, keeping the gateway on loopback, and splitting "it's slow" into routing, cold start, and execution.

<a id="why"></a>

## 😮‍💨 为什么需要它？ / Why this skill?

把 AI 接到微信上是件很有吸引力的事：**你在手机上发一句话，电脑上的 Codex 就去干活。** 但真正跑起来之后，问题几乎都不在「能不能跑」，而在「到底哪一段没通」：

| 真实世界的坑 | 这个 Skill 的解法 |
| --- | --- |
| **以为通了，其实没回传**：任务日志显示成功，微信那头什么都没收到。 | **三条件验收**：微信通道已连接、Codex 跑在独立认证的 worker home、测试任务真的创建了文件**且**完成消息出现在微信会话里。少一条就不算成功。 |
| **只读沙箱里写不出文件**：Codex 明明「完成了」，目标文件却不存在。 | **强制 `workspace-write`**：文件写入任务必须用可写沙箱；只读跑法根本创建不了文件。 |
| **为了「方便」开了公网**：网关绑到 `0.0.0.0`、加了端口转发或 Tailscale，等于把本机执行能力挂在互联网上。 | **回环优先**：默认只绑 `127.0.0.1`；公网 / 局域网 / 端口转发除非你明确要求，否则一概不开。 |
| **密钥被写进提示词或日志**：排查问题时顺手 echo 一下环境变量，密钥就留在了 shell history 里。 | **零密钥纪律**：不索取、不打印、不复制、不把 API Key 放进提示词、日志、Skill 文件或 shell history。 |
| **「好慢」但不知道慢在哪**：模型路由、Codex 冷启动、Codex 执行混在一起，改了半天没改对地方。 | **三段归因**：先拆成对话模型路由 / Codex 冷启动 / Codex 执行，再动手；「一直在输入」不等于失败。 |
| **改配置改崩了**：没备份、没验证就重启，服务起不来。 | **先备份再改**：改动前备份配置，改动后先验证再重启，重启后复查服务状态。 |

它不制造「微信里有个万能 AI」的幻想。它保证的是：**当你说「配好了」，是真的配好了。**

---

<a id="features"></a>

## ✨ 核心能力 / What it does

### 1) ✅ 先验证，再宣称成功

Skill 在改动任何配置前，会先检查已安装的 OpenClaw 服务、当前通道与模型状态。一个「能工作」的结果必须同时满足三条：

1. **微信通道已连接。**
2. **Codex 跑在它自己单独认证的 worker home 里**，而不是借用桌面会话的环境凭据。
3. **一次测试任务真的创建了目标文件，并且完成消息出现在微信会话里。**

> 只凭任务退出码或网关日志**不算**送达证据。无法直接观察投递时，Skill 会请你发一张截图，而不是替你猜。

### 2) 🔒 安全的本地配置

- 网关保持绑定 **loopback**。不启用公网 URL、局域网绑定、Tailscale 暴露或端口转发，除非你明确要求。
- 绝不索取、打印、复制，或把模型 / API Key 放进提示词、日志、Skill 文件或 shell history。
- **有意义的配置改动前先备份**，保留你现有的设置。
- 只在编辑验证通过后才重启网关，重启后**重新检查服务状态**，不假定它起来了。

### 3) 🧪 Codex worker 的正确姿势

- **临时任务**：先在临时目录里 `git init` 成一个最小仓库，再在那里启动 Codex，避免污染你的项目。
- **文件写入任务必须用 `workspace-write` 沙箱**；只读运行创建不了文件，这是最常见的「假成功」来源。
- **小的、点名的文件任务**：验收只看三条——Codex 完成、目标文件存在、内容符合要求。不做逐字节比对、不做网络诊断、没有真实错误就不重试。
- **较大的项目工作**：使用经过验证的项目 worktree，并保留你已有的改动。
- **沟通节律**：Codex 一开始就告诉你，结束时只发**一条**结论（成功或失败）；不刷进度、不刷存在感。

### 4) ⏱️ 慢响应三段归因

「怎么这么慢」几乎总是三个不同的东西被混为一谈：

| 慢在哪 | 怎么判断 | 怎么处理 |
| --- | --- | --- |
| **对话模型路由** | 消息发出后到 Codex 启动之间就卡了很久 | 日常路由换更快的对话模型，Codex 继续当执行器 |
| **Codex 冷启动** | 进程刚拉起、首个 token 之前的等待 | 属于启动成本，别误判成执行慢 |
| **Codex 执行** | 真正在跑任务的时间 | 看任务记录与 worker 输出，而不是看「正在输入」动画 |

> 持续的「正在输入」状态**不是**失败的证据。先看任务记录与实际 worker 输出，再决定改什么。
> 如果旧会话仍绑定着更早的模型选择，**先开一个新的聊天会话**再测性能改进，否则你测的是旧配置。

### 5) 🎯 触发它的说法

- 在 Codex 里调用 `$wechat-clawbot-codex`
- 「帮我检查微信 ClawBot、OpenClaw 和 Codex 的连通性」
- 「微信那边收不到结果，帮我定位是哪一段断了」
- 「Codex 在只读沙箱里跑，文件没写出来」
- 「从微信发消息到 Codex 开始干活，为什么这么慢」

---

<a id="quick-start"></a>

## ⚡ 30 秒安装 / Quick start

### 1. 装进 Codex skills 目录

仓库根目录**就是**这个 skill，直接克隆成目标文件夹：

```bash
git clone https://github.com/Melinda-Mel/Codex-Wechat-Clawbot-Bridge.git \
  ~/.codex/skills/wechat-clawbot-codex
```

重启 Codex，或在新的对话里调用 `wechat-clawbot-codex`。

### 2. 确认四个前置都已经就位

```text
□ OpenClaw 已安装并运行
□ 腾讯微信 OpenClaw 插件已安装并登录
□ Codex CLI 已单独登录（不是借用桌面端的会话）
□ 一个可用的对话模型提供商已配置
```

这四件事缺一件，链路就走不通——Skill 会先帮你确认现状，而不是先改配置。

### 3. 第一句话：先体检，不动手

```text
用 $wechat-clawbot-codex 检查微信 ClawBot → OpenClaw → Codex 的连通性，
逐段说明哪一段正常、哪一段没通，先不要改任何配置。
```

### 4. 做一次最小真实验收

```text
在独立临时目录里让 Codex 创建一个 hello.txt，内容是 "clawbot ok"，
然后确认：文件存在、内容正确、完成消息真的出现在我的微信会话里。
```

这条命令同时覆盖了「沙箱可写」「Codex 真的执行」「微信真的回传」三个最容易假成功的地方。

---

<a id="how-it-works"></a>

## 🛠️ 工作原理 / Under the hood

```text
┌────────────────────────────  链路全景  ─────────────────────────────┐
│                                                                     │
│   微信 App                                                          │
│      │  你发一句话                                                  │
│      ▼                                                              │
│   WeChat ClawBot                       ← 腾讯微信 OpenClaw 插件     │
│      │                                                              │
│      ▼                                                              │
│   OpenClaw 网关（绑定 loopback）        ← 本地服务，不是公网 webhook │
│      │                                                              │
│      ▼                                                              │
│   对话模型（负责路由与开口）                                          │
│      │                                                              │
│      ▼                                                              │
│   Codex CLI（独立认证的 worker home）                              │
│      │  在临时 git 目录 / 项目 worktree 里执行                      │
│      │  workspace-write 沙箱                                        │
│      ▼                                                              │
│   结果消息回传到微信会话                                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Skill 自己的决策循环：**

```text
检查现状（服务 / 通道 / 模型 / Codex 认证）
      │
      ├─ 有缺失 → 说明缺哪一段，按需最小改动（先备份）
      │
      ├─ 链路已通 → 跑一次测试任务
      │                 │
      │                 ├─ 文件存在 + 内容正确 + 微信收到完成消息 → 成功
      │                 └─ 任一条不满足 → 定位到具体一段，再改
      │
      └─ 慢 → 拆成「路由 / 冷启动 / 执行」三段定位，改对那一段
```

**为什么强调「独立认证的 worker home」？** 因为桌面 Codex 会话的环境凭据不一定会被后台 worker 继承。如果 worker 借用的是桌面会话的凭据，你可能在本地看到一切正常，而在真正的后台执行里认证失败——这是这条链路最隐蔽的一类问题。

---

## 📁 目录结构 / Repository layout

```text
Codex-Wechat-Clawbot-Bridge/
├── SKILL.md      # Codex 加载的 Skill 本体：验证、配置、worker 行为、排障
├── README.md     # 简体中文说明（本文件）
├── README.en.md  # English README
└── LICENSE       # MIT
```

技能装好后的位置：

```text
~/.codex/skills/wechat-clawbot-codex/   # 仓库内容直接放在这里
```

---

<a id="security"></a>

## 🔒 安全边界 / Security & privacy

这条链路把「本机执行代码」的能力接到了「能在微信上被触发」的位置，所以边界必须写清楚：

- **默认只走回环地址。** 网关不开放公网 URL、不做局域网绑定、不启用 Tailscale 暴露、不加端口转发——除非你明确要求。
- **不碰密钥。** 不索取、不打印、不复制模型 / API Key，也不允许它们出现在提示词、日志、Skill 文件或 shell history 里。
- **有改动先备份。** 任何有意义的配置改动之前先备份原文件，保留你已有的设置。
- **可写范围受控。** 文件写入任务跑在 `workspace-write` 沙箱里；临时任务用一次性临时目录，项目任务用独立 worktree，并保留你已有的改动。
- **先验证再重启。** 配置编辑验证通过后才重启网关，重启后复查服务状态。
- **本仓库不含任何凭据。** 没有 API Key、没有 token、没有账号信息。

> ⚠️ 这个 Skill 是**本机集成**，不是公网 webhook 服务。如果你的目标是「任何人都能在微信上调用我的机器」，那不是本项目的设计目标——请先想清楚暴露面再动手。

---

## 🚧 它不做什么 / What it doesn't do

| 不做 | 原因 |
| --- | --- |
| ❌ 安装或代登录 OpenClaw / 微信插件 | 属于环境前置，需要你本人完成 |
| ❌ 替你绑定微信账号或扫码登录 | 账号操作必须由人完成 |
| ❌ 默认开放公网访问 | 安全默认值就是回环；暴露需要你明确要求 |
| ❌ 用日志「证明」消息已送达 | 只认微信会话里真实出现的完成消息 |
| ❌ 绕过 Codex 的独立认证 | worker 必须跑在它自己的认证环境里 |

<a id="requirements"></a>

## 📋 前置要求 / Requirements

需要已安装并配置好：

- **OpenClaw**（本地网关）
- **腾讯微信 OpenClaw 插件**（微信通道）
- **Codex CLI**，并且已经**单独登录**
- **一个可用的对话模型提供商**

---

## 🤝 贡献 / Contributing

欢迎 Issue 与 PR：

- **排障案例**：遇到过特殊的「假成功」或认证问题？欢迎补充到 `SKILL.md` 的验证章节。
- **平台适配**：不同系统上 OpenClaw 的服务管理方式不同，欢迎补充说明。
- **链路演进**：微信插件或 OpenClaw 改了通道行为时，更新读取状态的方法。
- 如果它帮你省下了「日志写着成功、微信没有消息」的那个下午，点一个 ⭐️ 会让下一个人更容易找到它。

## 📄 License

[MIT](./LICENSE) © Codex-Wechat-Clawbot-Bridge contributors

<div align="center">
<sub>微信 / WeChat 是腾讯公司的商标；OpenClaw 与 Codex 分属其各自所有者。本项目为独立的第三方 Skill，与上述公司无关联。</sub>
<br><br>
<sub>If it's not in the chat, it didn't happen.</sub>
</div>
