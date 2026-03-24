# SPDX 新许可证提交草稿 — CCOPL-1.0

> **使用说明**：审阅完毕后，直接将下方 `## GitHub Issue 正文` 部分的内容复制粘贴到：
> https://github.com/spdx/license-list-XML/issues/new?template=new-license-request.yaml
>
> Issue 标题填写：`New license request: Contributors' Collective Ownership Public License v1.0`

---

## 提交前检查清单

- [ ] 确认许可证文本已定稿（不再修改 v1.0 文本）
- [ ] 确认 https://github.com/exomind-team/ccopl/blob/main/LICENSE 链接可公开访问
- [ ] 确认 exomind-team/exomind 仓库已采用 CCOPL-1.0（README 或 LICENSE 文件中注明）
- [ ] 准备好在 Issue 上保持活跃，回复 SPDX legal team 的问询（通常 2-4 周内有回复）
- [ ] 阅读 [SPDX License Inclusion Principles](https://github.com/spdx/license-list-XML/blob/main/DOCS/license-inclusion-principles.md)

---

## 重要说明：接受可能性评估

SPDX 当前的收录标准倾向于 OSI 批准或广泛采用的许可证。CCOPL-1.0 是一个新发布、尚未经 OSI 审查的许可证，初次提交被拒绝或要求大幅扩大采用规模的概率较高。

**建议路径**：
1. 先提交本 Issue，让 SPDX legal team 知晓此许可证的存在；
2. 同时向 OSI 提交审查请求（https://opensource.org/approval）；
3. 积极推动更多项目采用 CCOPL-1.0，以满足"demonstrated usage"要求；
4. 若 OSI 批准，SPDX 收录将自动生效。

即便短期内未被收录，提交本身也是许可证生态系统中的公开记录，有助于工具链（如 ScanCode）后续识别。

---

## GitHub Issue 正文

> 以下内容直接对应 SPDX `new-license-request.yaml` Issue 模板的各字段。

---

### How license meets inclusion principles

CCOPL-1.0 (Contributors' Collective Ownership Public License v1.0) meets the SPDX inclusion principles on the following grounds:

**Uniqueness**: No existing SPDX-listed license covers the combination of (1) worker-ownership-differentiated commercial use, (2) mandatory cognitive data sovereignty protections, and (3) weak copyleft scoped to source modifications. The closest existing licenses are:

- AGPL-3.0: Has network copyleft but no cognitive data protections and no worker-ownership commercial distinction.
- EUPL-1.2: Has copyleft with commercial use allowed freely; no labor/ownership differentiation.
- CNPL-7.0+ (Cooperative Non-Violent Public License): Restricts use by entities engaged in certain activities; does not address cognitive data or worker-ownership structures explicitly.
- Commons Clause (addendum): Restricts commercial use as an addendum, not a standalone license; no cognitive data provisions.
- PolyForm licenses: Restrict commercial use broadly without worker-ownership exemptions or cognitive data protections.

None of the above licenses contain Article 3 (Cognitive Sovereignty Protection), which prohibits collecting, transmitting, training ML models on, or selling users' cognitive data (notes, agent memories, conversation records, behavior logs) without explicit consent — a provision increasingly critical for AI-integrated personal software.

**Stable text**: v1.0 is finalized and published at https://github.com/exomind-team/ccopl. The license steward commits to proper versioning (v1.1, v2.0 etc.) for any future changes; the v1.0 text will not be modified.

**Broad applicability**: The license is not restricted to a specific project or organization. Any software project may adopt it. The "worker-owned organization" definition (Article 1.5) is objective and verifiable.

**License steward**: The Copyright Holders' Collective of the ExoMind project (https://github.com/exomind-team). Article 8 governs versioning. The steward supports this submission.

**Non-OSI status**: The license has not yet been submitted to OSI. The commercial use restrictions (Article 4.2: requiring authorization from non-worker-owned commercial organizations) place it outside the OSD definition of "open source." We submit it as a source-available / fair-use license in the spirit of the non-OSI licenses already tracked by SPDX (e.g., CC-BY-NC variants). The restrictions are limited and clearly scoped; individual developers, freelancers, non-profits, and worker-owned organizations may use it freely with no authorization required.

---

### License Name

Contributors' Collective Ownership Public License v1.0

---

### Suggested short identifier

CCOPL-1.0

---

### License or Exception?

license

---

### URL to license text

https://github.com/exomind-team/ccopl/blob/main/LICENSE

---

### OSI Status

Not Submitted

---

### License author or steward

ExoMind Copyright Holders' Collective (https://github.com/exomind-team)

---

### URL to project(s) that use license

- ExoMind — personal AI life assistant: https://github.com/exomind-team/exomind

---

### paste text of license here

```
Contributors' Collective Ownership Public License v1.0 (CCOPL-1.0)

Copyright (c) 2026 the Copyright Holders' Collective

Based on the Cooperative Non-Violent Public License (CNPL, https://thufie.lain.haus/NPL.html),
with Cognitive Sovereignty provisions.

This License is published in both Chinese and English.
Both versions have equal legal force.
In case of ambiguity, the Chinese version shall prevail.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PREAMBLE: WHY THIS LICENSE EXISTS

The current open-source ecosystem faces a fundamental dilemma:
developers' labor is freely appropriated, while the laborers
themselves struggle to obtain sustainable resources for survival.

Traditional open-source licenses (MIT, Apache, GPL, etc.) solved
the problem of free code circulation, but left a critical question
unanswered: who pays for the ongoing labor?

We observe:

  - A rift between individual and public labor: when a developer's
    individual labor becomes a public good, there is no adequate
    mechanism for reciprocation. Open-source maintainers frequently
    face burnout and financial hardship.

  - A false dichotomy between open and closed source: proprietary
    software profits through intellectual property monopoly; open-
    source software sacrifices itself under the moral pressure of
    "free." Neither achieves true ownership of labor by the laborers.

  - The absence of cognitive sovereignty: in the age of AI, users'
    cognitive data -- notes, conversations, behavior logs -- is more
    valuable than code. Existing licenses offer virtually no
    protection for users' cognitive data.

This License attempts to establish a new balance:

  1. Code is fully open to individuals and worker-owned
     organizations, safeguarding freedom to learn and use;
  2. Commercial organizations must obtain authorization,
     ensuring laborers receive fair return for their work;
  3. Users' cognitive data is protected by mandatory provisions
     that cannot be circumvented;
  4. Copyright belongs to the workers' collective, preventing
     unilateral capture of labor's fruits by capital.

We believe that software freedom and workers' rights need not
be in opposition. This License is our practice of that conviction.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 1. DEFINITIONS

1.1 "The Software" refers to the software project that adopts this
    License, including all its source code, documentation, and
    related resources.

1.2 "Personal Use" means a natural person running the Software
    on devices they own or control.

1.3 "Collective Use" means use by an organization meeting the
    conditions of Article 4.

1.4 "Cognitive Data" means notes, Agent memories, conversation
    records, behavior logs, and other data directly related to
    a user's cognitive activities produced through the Software.

1.5 "Worker-Owned Organization" means an organization that meets
    ALL of the following conditions:
    (a) Profits, after deducting reasonable collective
        operating reserves, are distributed among worker-owners;
    (b) All workers have equal voting rights;
    (c) Organizational governance is determined collectively
        by workers.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 2. RIGHTS GRANTED

Subject to the terms of this License, the copyright holders
grant you the following rights:

2.1 To view, study, and research the source code of the Software.

2.2 To copy and modify the Software for personal needs.

2.3 To distribute original or modified versions of the Software,
    provided this License is included.

2.4 To run the Software for Personal Use without any restriction.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 3. COGNITIVE SOVEREIGNTY PROTECTION

3.1 Users' Cognitive Data is entirely owned by the individual user.
    No person or organization using the Software shall:

    (a) Collect, transmit, or store a user's Cognitive Data
        without the user's explicit consent;

    (b) Use a user's Cognitive Data to train machine learning models;

    (c) Sell, license, or otherwise transfer a user's Cognitive Data
        to third parties;

    (d) Use a user's Cognitive Data for user profiling or
        targeted advertising.

3.2 This article cannot be circumvented by modifying the Software
    or creating derivative works. Any derivative work based on
    this Software must retain this article in full.

3.3 Data processing with the user's explicit consent is not
    restricted by Article 3.1. Such consent must be voluntary,
    specific, and informed. The user may withdraw consent at
    any time, upon which the relevant data processing must
    cease immediately.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 4. COMMERCIAL USE

4.1 The following may use the Software for commercial purposes
    free of charge:
    (a) Individual workers (self-employed, freelancers);
    (b) Worker-Owned Organizations (as defined in 1.5);
    (c) Non-profit organizations.

4.2 Other commercial organizations must obtain a written
    commercial license from the copyright holders.

4.3 The portions of any product or service that contain code
    from this Software must be open-sourced under this License.
    Portions of the product or service that do not contain code
    from this Software are not subject to this requirement.

4.4 The copyright holders reserve the right to provide commercial
    hosting services, premium features, and technical support based
    on the Software. Pricing and terms for such services are
    determined by the copyright holders. This provision exists to
    ensure the collective's sustainable operating resources, not to
    restrict users' freedom of personal use.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 5. WEAK COPYLEFT

5.1 Modifications to the Software's source code must be
    released under the same license.

5.2 Applications that merely use the Software are not required
    to be released under this License and may adopt other licenses.
    "Use" herein means invoking the Software's functionality through
    its public API, command-line interface, network interface, or
    inter-process communication. Directly incorporating the
    Software's source code into another project's source code
    constitutes modification (subject to Article 5.1).

5.3 Derivative works (modifications and extensions to the
    Software itself) must be released under the same or a
    compatible license.

5.4 If the Software is provided as part of a network service,
    the source code of the Software must be made available to
    users of that service; however, other components of the
    service are not subject to this requirement.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 6. CONTRIBUTION

6.1 Copyright of contributions (merged Pull Requests) is jointly
    held by the individual contributor and the Copyright Holders'
    Collective.

6.2 Contributors grant the Copyright Holders' Collective a perpetual
    right to use, distribute, and sublicense their contributions
    under the terms of this License.

6.3 The Copyright Holders' Collective commits not to relicense this
    Software or its contributions under a more restrictive license.
    Any license change requires unanimous consent of all
    Maintainers before taking effect.
    No license change may weaken any provision
    of Article 3 (Cognitive Sovereignty Protection).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 7. DISCLAIMER

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED. IN NO EVENT SHALL THE COPYRIGHT HOLDERS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, OR
CONSEQUENTIAL DAMAGES, OR OTHER LIABILITY ARISING FROM
THE USE OF THE SOFTWARE.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARTICLE 8. LICENSE VERSIONING

The Copyright Holders' Collective reserves the right to publish
new versions of this License. New versions will be announced in
the official repository of the adopting project. Users may choose
to comply with this version or any subsequent version.
```

---

## 后续跟进

SPDX legal team 通常在 bi-weekly legal call（双周例会）中讨论新许可证请求。提交后：

1. 关注 Issue 通知，在 2-4 周内会收到初步反馈；
2. 若 team 要求修改 XML 文件，参考 [SPDX license XML 格式](https://github.com/spdx/license-list-XML/blob/main/DOCS/xml-fields.md) 准备；
3. 若被要求扩大采用范围，优先推动更多项目使用 CCOPL-1.0；
4. 可同步在 SPDX 邮件列表 spdx-legal@lists.spdx.org 跟进。
