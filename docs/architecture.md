# 多模型协作架构

> 一套面向单台 Windows 电脑的多模型协同开发方案。核心思路：**把模型当成偏科的团队成员来分工，用脚手架和机械护栏控质量、控安全。**
>
> 可交互版本：用浏览器打开 [`live-demo.html`](live-demo.html)，点节点看讲解。讲解页展示的是作者完整的多设备版本（Mac + Win + 云端中转），本文和仓库是 Windows 单机精简版。

---

## 一、多模型协作架构

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 40, "rankSpacing": 55}} }%%
flowchart TB
    Human(["👤 人 · 负责人<br/>需求定义 · 方案拍板 · 推送终审"])

    subgraph L1["① 主控层 · 双主控可热切换"]
        direction LR
        Claude["<b>Claude Code · 主控</b><br/>架构拆解 · 定接口与验收<br/>前端视觉 · 合并验收 · 提交发布"]
        GeminiMain["<b>Antigravity / Gemini · 备用主控</b><br/>讨论稿 · 脑暴 · 文案交互<br/>额度紧张时读交接单接棒"]
        Claude <==>|"写交接单 / 接棒"| GeminiMain
    end

    subgraph L2["② 调度层 · agent-kit"]
        direction LR
        AgyAsk["<b>agy-ask · 只读顾问</b><br/>Gemini 独立出方案<br/>--copy 改文案与交互"]
        GrokAsk["<b>grok-ask · 只读反方</b><br/>专挑高风险方案漏洞<br/>附推翻实验"]
        CodexW["<b>codex-worker · 主力执行</b><br/>--code 写代码 · --review 审高风险 diff<br/>--net 调研"]
    end

    subgraph L3["③ 护栏与凭据"]
        direction LR
        Hooks["<b>机械护栏（钩子）</b><br/>bg-guard 拦裸后台 · secret-guard 拦泄密"]
        Secret["<b>凭据注入</b><br/>sops + age 加密存放<br/>secret run 按名注入 · 输出 [REDACTED]"]
    end

    subgraph L4["④ 各放各处"]
        direction LR
        Git["<b>代码 · Git</b><br/>并行会话各开 worktree<br/>提交推送只由主控做"]
        Docs["<b>资料目录</b><br/>讨论稿 · 截图 · 交付件<br/>不放进代码仓库根目录"]
    end

    Human ==>|"需求 / 拍板"| L1
    L1 -->|"派活"| AgyAsk & GrokAsk & CodexW
    AgyAsk -.->|"独立方案 / 文案建议"| L1
    GrokAsk -.->|"≤3 条漏洞 + 推翻实验"| L1
    CodexW -.->|"代码改动 / 实测回执"| L1
    L1 ==>|"全程经钩子"| Hooks
    CodexW -->|"用 Key 时"| Secret
    Hooks ==>|"提交 / 推送"| Git

    classDef human fill:#f1f5f9,stroke:#334155,stroke-width:2px,color:#0f172a
    classDef lead fill:#eef2ff,stroke:#4f46e5,stroke-width:2px,color:#1e1b4b
    classDef kit fill:#ecfdf5,stroke:#059669,stroke-width:1.5px,color:#064e3b
    classDef guard fill:#fff1f2,stroke:#e11d48,stroke-width:1.5px,color:#4c0519
    classDef sync fill:#f0f9ff,stroke:#0284c7,stroke-width:1.5px,color:#0c4a6e
    class Human human
    class Claude,GeminiMain lead
    class AgyAsk,GrokAsk,CodexW kit
    class Hooks,Secret guard
    class Git,Docs sync
```

> 图例：粗实线 = 主流程（需求、强制经过的护栏）；细实线 = 派活 / 调用；虚线 = 回执。

### 设计要点
1. **按模型性格分工**：Claude 主管拆解、审美与验收；Gemini 当独立军师和文案交互顾问（额度紧张时接棒主控）；Codex 承接成块后端/脚本、高风险审查和调研；Grok 只在高风险方案上当反方挑错。
2. **双主控热切换**：两家额度池独立，切主控前落盘约 30～40 行的 `.agent-handoff.md`（记录目标、已拍板决定、已验证/未验证状态和活跃 worker），另一家读完接棒。
3. **机械护栏替代口头提醒**：能写成脚本或钩子硬拦的，不只写进提示词——防野后台丢任务、防明文读私钥、防明文密钥入库。
4. **派活脚本把规矩写死**：`codex-worker` 的三个档位各自固定规则和回执格式（Windows 上 Codex 沙箱不稳，三档都不开沙箱，靠规则约束）；`agy-ask` 用只读白名单、`grok-ask` 用 plan 模式，都只读；主控不裸调 `codex exec`。

### 「高风险三类」

`grok-ask` 反方审稿和 `codex-worker --review` 只用在这三类上，按你的项目改：

- 硬件通信或烧录（改协议、刷固件）
- 可能丢数据或泄露凭据（存储迁移、删除逻辑、凭据处理）
- 高风险的用户承诺（对外文案里写到的功能、数字、保证）
