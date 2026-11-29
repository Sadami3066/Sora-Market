# Sora Market

[English](README.md) | 简体中文

[Sora](https://github.com/Sadami3066/Sora) 官方插件、技能与远程 MCP 市场仓库。本仓库发布 **ECDSA 签名索引**（`https://sadami3066.github.io/Sora-Market/registry.json`）并托管经验证的 `.ddp` / `.zip` 制品，不包含客户端源码。

## 市场内容

- **插件** — 以 `.ddp` 分发的签名包，为 Sora 增加工具、技能、提示词段与页面。每个包都带 Ed25519 发布者签名；客户端在安装前校验整包哈希、发布者签名与清单元数据（id、版本、API level、最低宿主版本）。
- **技能** — `.zip` 包，内含单一技能目录与 `SKILL.md`，可在 Sora 里全局启用或按工作区启用。
- **远程 MCP 连接器** — Streamable HTTP MCP 服务器的连接模板与授权提示；索引中不保存凭据，也不包含本地命令。

条目均为中英双语（`zh` / `en`），带类型、分类与版本号。图标（≤ 128 KB 的 PNG）与可选的竖版预览图同样由本仓库分发。

## 提交条目

前置要求：Node.js ≥ 22 与 `git`（无第三方 npm 依赖）。

1. **编写条目清单**：参考 `entries/sample.json`，在 `entries/plugin/`、`entries/skill/` 或 `entries/mcp/` 下新建 JSON：
   - 填写完整的中英双语 `name` / `summary` / `description` / `tags`、全局唯一 `id` 与版本号 `version`；
   - 插件条目需声明 `plugin.apiLevel = 7`、`plugin.minHostVersion >= "2.0.0"`、`plugin.publisherKeyId`（`ed25519:...`）及插件实际需要的 `plugin.requiredAccess`（`normal` / `adb` / `root`）；
   - 将图标放入 `icons/<name>.png`（≤ 128 KB）；插件预览图可放 `previews/`，以 `https://raw.githubusercontent.com/Sadami3066/Sora-Market/master/previews/<file>` 引用。
2. **填写制品校验值**：为公开可下载的 `.ddp`（≤ 50 MB）或技能 `.zip`（≤ 20 MB）计算 `sha256sum` 与字节 `size`。
3. **本地校验并提交 PR**：

```bash
node scripts/publish.mjs
node scripts/validate.mjs --no-sig
```

PR 会自动运行 `validate.yml` 做格式校验；维护者依据[上架审查清单](PR_REVIEW.md)与[市场治理政策](https://github.com/Sadami3066/Sora/blob/main/docs/plugins/market-policy.md)审核并合并到 `master` 后，`release.yml` 用 `MARKET_PRIVATE_KEY` 签名 `registry.json`、部署到 GitHub Pages 并回读线上内容逐字节比对。每日巡检会重新校验每个已发布制品的 `sha256` 与体积，插件还会核对包内清单与发布者签名。

## 目录结构

| 路径 | 说明 |
|---|---|
| `entries/{plugin,skill,mcp}/` | 条目源清单（一个条目一个 JSON；`registry.json` 由脚本生成，勿手改） |
| `icons/` · `previews/` | 条目图标与插件竖版预览图，经 GitHub Pages 分发 |
| `keys/market-public.pem` | 索引验签用的 ECDSA P-256 公钥（私钥仅存 CI Secret，不入库） |
| `scripts/` | `publish.mjs`、`validate.mjs`、`sign.mjs`、`verify-ddp.mjs` |
| `.github/workflows/` | PR 格式校验、签名 Pages 部署与每日制品巡检 |

> [!NOTE]
> `Sora-Market` 保持 `master` 为默认分支，以维持既有预览图链接（`raw.githubusercontent.com/.../master/previews/...`）稳定。

## 相关链接

- 主仓库与插件开发指南：[Sadami3066/Sora](https://github.com/Sadami3066/Sora) · [插件开发文档](https://github.com/Sadami3066/Sora/blob/main/docs/plugins/README.md)
- 上架、更新或下架请求：在本仓库提交 Issue / PR；安全问题请私下反馈。

## 许可

脚本与工作流采用 [Apache-2.0](LICENSE) 开源。
