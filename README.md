# CCOPL — 贡献者集体所有制公共许可证

**贡献者集体所有制公共许可证 v1.0**
Contributors' Collective Ownership Public License v1.0

> **你写的代码给别人赚了钱，这个许可证让他们必须给你回报。**

---

## 这是什么

CCOPL（CCOPL-1.0）是一个为开源贡献者设计的软件许可证。它在保持代码自由流通的同时，要求商业组织为使用开源劳动支付对价，同时强制保护用户的认知数据主权。

中英双语版本具有同等法律效力，如有歧义以中文版为准。

---

## 为什么需要它

MIT/Apache/GPL 解决了代码的自由流通，但没有解决：

- **谁来为持续的开源劳动买单？** 维护者频繁面临倦怠和经济困难
- **用户的思维数据归谁所有？** AI 时代里，你的笔记、对话、行为日志比代码更值钱，但现有许可证几乎不保护它们
- **劳动成果被资本单方控制** — 版权结构决定了谁真正拥有这些代码

CCOPL 的答案：让代码对个人和劳动者免费，让商业组织付费，让认知数据永远归用户所有。

---

## 与现有许可证的对比

| 特性 | MIT | GPL | Apache | **CCOPL** |
|------|-----|-----|--------|-----------|
| 个人免费使用 | ✓ | ✓ | ✓ | ✓ |
| 商业使用须授权 | ✗ | ✗ | ✗ | **✓** |
| 修改必须开源 | ✗ | ✓ | ✗ | **✓（仅修改部分）** |
| 调用无需开源 | ✓ | ✗ | ✓ | **✓** |
| 认知数据保护 | ✗ | ✗ | ✗ | **✓（强制条款）** |
| 版权归贡献者集体 | ✗ | ✗ | ✗ | **✓** |

---

## 四大特性

1. **贡献者集体所有制** — 著作权归所有贡献者集体共有，不被任何单一主体独占
2. **认知主权保护** — 用户的思维数据（笔记、对话、行为日志）不可被收集、训练模型、出售或用于画像
3. **弱传染性** — 修改本软件的源代码必须开源；但仅通过 API/接口调用的应用无需开源
4. **商业授权机制** — 个人劳动者、劳动者所有组织、非营利组织免费；其他商业组织须获书面授权

---

## 与现有许可证的对比 / Comparison with Existing Licenses

我们调研了 12 个类似许可证（CNPL、ACSL、PPL、HL3、SSPL、BSL、FSL 等），CCOPL 的核心独特性如下：

| 特性 | CCOPL | CNPL | ACSL | PPL | HL3 | SSPL |
|------|:---:|:---:|:---:|:---:|:---:|:---:|
| 贡献者集体著作权 | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 认知主权保护 | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 弱传染性 | ✅ | ✅ | ❌ | ✅ | ❌ | ✅（极强） |
| 商业授权差异化 | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |

CCOPL 拥有两个**全球首创**条款：**认知主权保护**（第三条）与**贡献者集体著作权**（第六条）。在所有已知开源许可证中，尚无其他许可证同时具备这两项特性。

### 参考许可证 / References

- CNPL (Cooperative Non-Violent Public License): https://thufie.lain.haus/NPL.html
- ACSL (Anti-Capitalist Software License): https://anticapitalist.software/
- PPL (Peer Production License): https://wiki.p2pfoundation.net/Peer_Production_License
- HL3 (Hippocratic License 3.0): https://firstdonoharm.dev/
- Ethical Source Movement: https://ethicalsource.dev/

---

## 如何使用

将本仓库的 `LICENSE`（英文）和 `LICENSE-zh`（中文）复制到你的项目根目录，替换原有许可证文件即可。

```
your-project/
├── LICENSE       # 英文版（CCOPL-1.0）
├── LICENSE-zh    # 中文版（CCOPL-1.0）
└── ...
```

在你的项目 README 中注明：

```
This project is licensed under the Contributors' Collective Ownership Public License v1.0 (CCOPL-1.0).
See LICENSE and LICENSE-zh for details.
```

---

## 已采用此许可证的项目

| 项目 | 描述 |
|------|------|
| [ExoMind](https://github.com/exomind-team/exomind) | 个人/集体的生命成长助手，本地优先、事件驱动的 AI 系统 |

*如果你的项目采用了 CCOPL，欢迎提交 PR 添加到此列表。*

---

---

# CCOPL — Contributors' Collective Ownership Public License

**Contributors' Collective Ownership Public License v1.0 (CCOPL-1.0)**

> **Your code made money for others. This license makes them give back.**

---

## What is this

CCOPL (CCOPL-1.0) is a software license designed for open-source contributors. It keeps code freely available while requiring commercial organizations to compensate for the use of open-source labor, and mandatorily protects users' cognitive data sovereignty.

Both Chinese and English versions carry equal legal force. In case of ambiguity, the Chinese version prevails.

---

## Why it's needed

MIT/Apache/GPL solved free code circulation, but left open:

- **Who pays for ongoing open-source labor?** Maintainers routinely face burnout and financial hardship
- **Who owns users' cognitive data?** In the AI era, your notes, conversations, and behavior logs are worth more than code — yet existing licenses barely protect them
- **Labor captured unilaterally by capital** — copyright structure determines who truly owns the code

CCOPL's answer: free for individuals and workers, paid for commercial organizations, and cognitive data always belongs to the user.

---

## Comparison with existing licenses

| Feature | MIT | GPL | Apache | **CCOPL** |
|---------|-----|-----|--------|-----------|
| Free for personal use | ✓ | ✓ | ✓ | ✓ |
| Commercial use requires license | ✗ | ✗ | ✗ | **✓** |
| Modifications must be open-sourced | ✗ | ✓ | ✗ | **✓ (modified parts only)** |
| API callers don't need to open-source | ✓ | ✗ | ✓ | **✓** |
| Cognitive data protection | ✗ | ✗ | ✗ | **✓ (mandatory clause)** |
| Copyright held by contributors' collective | ✗ | ✗ | ✗ | **✓** |

---

## Four Key Features

1. **Contributors' Collective Ownership** — Copyright is collectively held by all contributors; no single entity can monopolize it
2. **Cognitive Sovereignty Protection** — Users' cognitive data (notes, conversations, behavior logs) cannot be collected, used for model training, sold, or used for profiling
3. **Weak Copyleft** — Modifications to the source code must be open-sourced; applications that merely call via API/interface need not be
4. **Commercial Licensing Mechanism** — Free for individual workers, worker-owned organizations, and non-profits; other commercial organizations must obtain written authorization

---

## Comparison with Existing Licenses

We surveyed 12 similar licenses (CNPL, ACSL, PPL, HL3, SSPL, BSL, FSL, etc.). CCOPL's core differentiators:

| Feature | CCOPL | CNPL | ACSL | PPL | HL3 | SSPL |
|---------|:---:|:---:|:---:|:---:|:---:|:---:|
| Contributors' Collective Copyright | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Cognitive Sovereignty Protection | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Weak Copyleft | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ (very strong) |
| Differentiated Commercial Licensing | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |

CCOPL introduces two **world-first** provisions: **Cognitive Sovereignty Protection** (Article 3) and **Contributors' Collective Copyright** (Article 6). No other known open-source license combines both.

### References

- CNPL (Cooperative Non-Violent Public License): https://thufie.lain.haus/NPL.html
- ACSL (Anti-Capitalist Software License): https://anticapitalist.software/
- PPL (Peer Production License): https://wiki.p2pfoundation.net/Peer_Production_License
- HL3 (Hippocratic License 3.0): https://firstdonoharm.dev/
- Ethical Source Movement: https://ethicalsource.dev/

---

## How to Use

Copy `LICENSE` (English) and `LICENSE-zh` (Chinese) from this repository to the root of your project, replacing any existing license files.

```
your-project/
├── LICENSE       # English version (CCOPL-1.0)
├── LICENSE-zh    # Chinese version (CCOPL-1.0)
└── ...
```

Add to your project README:

```
This project is licensed under the Contributors' Collective Ownership Public License v1.0 (CCOPL-1.0).
See LICENSE and LICENSE-zh for details.
```

---

## Projects Using This License

| Project | Description |
|---------|-------------|
| [ExoMind](https://github.com/exomind-team/exomind) | Personal/collective life growth assistant, a local-first, event-driven AI system |

*If your project uses CCOPL, feel free to submit a PR to add it to this list.*
