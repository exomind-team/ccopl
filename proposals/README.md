# Proposals 目录说明

本目录用于存放 `CCOPL` 的讨论草案、修订提案与配套说明。

## 重要说明

- 本目录中的文件是 `discussion drafts（讨论草案，讨论稿）`
- 这些文件**不是**正式许可证文本
- 正式生效文本仍以仓库根目录下的 `LICENSE` 与 `LICENSE-zh` 为准

## 当前文件

- `2026-03-30-ccopl-1.1-boundary-clarification-draft.md`
  - `CCOPL-1.1` 的核心讨论稿
  - 说明为什么需要修订、建议修哪些条款、哪些内容暂不纳入 `1.1`

- `2026-03-30-ccopl-1.1-issue-draft.md`
  - 可直接复制到 GitHub Issue 的草稿
  - 用于先收敛修订范围和争议点

- `2026-03-30-ccopl-1.1-pr-draft.md`
  - 可直接复制到 GitHub PR 描述的草稿
  - 用于提交只包含讨论材料的 `discussion PR`

- `2026-03-30-ccopl-1.1-license-draft-zh.md`
  - `CCOPL-1.1` 中文候选文本
  - 供讨论正式条文时直接审阅

- `2026-03-30-ccopl-1.1-license-draft.md`
  - `CCOPL-1.1` 英文候选文本
  - 用于与中文稿并行校对

## 建议流程

建议按以下顺序推进：

1. 提 `Issue`
   - 先讨论 `CCOPL-1.1` 是否只做“边界澄清版”

2. 提 `discussion PR`
   - 只把讨论文档放进 `proposals/`
   - 不直接修改正式 `LICENSE`

3. 讨论收敛后再提正式 PR
   - 修改 `LICENSE`
   - 修改 `LICENSE-zh`
   - 视需要同步修改 `README.md` / `README-zh.md`
   - 如有必要补充 `TRADEMARK.md`、`CONTRIBUTING.md`、`CLA.md`

## 当前建议

`CCOPL-1.1` 这一轮建议优先解决以下四类问题：

1. `受覆盖代码（covered code，受覆盖代码）` 与 `独立作品（independent work，独立作品）` 的定义
2. `商业授权` 与 `弱传染` 的关系
3. 网络服务场景下的源码公开边界
4. `贡献共同持有` 的触发条件
