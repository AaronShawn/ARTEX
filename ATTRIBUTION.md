# 来源与署名 / Attribution & Provenance

## 原出处 / Original Source

- **项目 / Project**: ARTEX — AI 自主渗透测试系统 / AI Autonomous Penetration Testing System
- **原作者 / Original author**: Autumn-27
- **原始仓库 / Original repository**: <https://github.com/Autumn-27/ARTEX>
- **上游维护仓库 / Upstream maintained repository**: <https://github.com/RuoJi6/ARTEX>（由原作者 RuoJi6 继续维护 / continued by the original developer RuoJi6）
- **本仓库 / This repository**: <https://github.com/AaronShawn/ARTEX>（`RuoJi6/ARTEX` 的副本 / a copy of `RuoJi6/ARTEX`）

本仓库基于 `RuoJi6/ARTEX` 的 `v0.3.44` 快照（提交 `8f7e6fa9c33fc1d472afeecfa9d05f1651e57bec`，2026-12-25），完整保留原始 Git 提交历史与全部标签。

This repository is based on the `v0.3.44` snapshot of `RuoJi6/ARTEX` (commit `8f7e6fa9c33fc1d472afeecfa9d05f1651e57bec`, 2026-12-25), with the full original Git commit history and all tags preserved.

## 许可 / License

- 本项目沿用上游的 **GNU Affero General Public License v3.0（AGPL-3.0）**，`LICENSE` 文件未作修改。
- 代码与文档的版权归原作者及各贡献者所有；本仓库不主张对上游作品的原创权利。
- This project continues under the upstream **AGPL-3.0** license; `LICENSE` is unmodified. Copyright remains with the original authors and contributors.

## 本副本的修改 / Changes in This Copy

依据 AGPL-3.0 对修改进行说明 / In accordance with AGPL-3.0, the modifications are marked below:

1. **仓库自引用链接**：将指向上游维护仓库的自引用地址由 `RuoJi6/ARTEX` 更新为 `AaronShawn/ARTEX`，包括 README 中的 `git clone` 与 Releases 链接、脚本与前端中的 raw 文件地址、自动更新检查的 Release 源（`selfupdate/github.go`）以及相关测试。 / Repository self-references (`RuoJi6/ARTEX` → `AaronShawn/ARTEX`) were updated across README files, scripts, frontend raw-file URLs, the self-update release source (`selfupdate/github.go`), and corresponding tests.
2. **Go 模块路径**：`go.mod` 中的模块路径由 `github.com/Autumn-27/artex` 改为 `github.com/AaronShawn/ARTEX`，并同步更新全部内部 import 路径。 / The Go module path was changed from `github.com/Autumn-27/artex` to `github.com/AaronShawn/ARTEX`, with all internal imports updated accordingly.
3. **来源声明**：在 `README.md`、`README_EN.md` 中补充原出处与来源声明，并新增本文件。 / Attribution sections were added to `README.md` and `README_EN.md`, and this file was added.

除上述修改外，其余源码、文档、许可证与上游保持一致。 / Apart from these changes, source code, documentation, and licensing remain identical to upstream.

## 保留的上游引用 / Preserved Upstream References

以下内容属于上游项目、第三方项目或上游发布的制品，未做改动，其权利归各自作者所有 / The following refer to upstream/third-party projects or artifacts published upstream and are left untouched; rights belong to their respective owners:

- 依赖 [`github.com/Autumn-27/norma`](https://github.com/Autumn-27/norma) SDK
- [`Autumn-27/ScopeSentry`](https://github.com/Autumn-27/ScopeSentry) 资产同步
- [`RuoJi6/AegisHook`](https://github.com/RuoJi6/AegisHook)、[`RuoJi6/CyberStrikeAI`](https://github.com/RuoJi6/CyberStrikeAI) 的设计参考与提示词参考
- 上游在线 Demo：<https://artex-demo-ruoji6.vercel.app/>
- 上游发布的容器镜像：`ruoji6/artex`、`ruoji6/artex-gateway`、`ruoji6/artex-sandbox`（如自行构建镜像，可通过 `ARTEX_IMAGE`、`ARTEX_GATEWAY_IMAGE`、`ARTEX_SANDBOX_IMAGE` 覆盖）
- `CHANGELOG.md` 中的历史记录（其中提到的 `Autumn-27/ARTEX`、`RuoJi6/ARTEX` 为当时的事实记录）

## 说明 / Notes

- 自动更新检查现已指向 `AaronShawn/ARTEX` 的 GitHub Releases；在该仓库发布正式 Release 之前，页面更新检查会提示暂无可用版本，这属预期行为。 / The self-update check now targets GitHub Releases of `AaronShawn/ARTEX`; until releases are published there, update checks will report no release available.
- Go 依赖（含 `github.com/Autumn-27/norma v0.4.3`）已通过 `go mod vendor` 存放于 `vendor/` 目录，本仓库可在无网络环境下直接 `go build -mod=vendor ./...` 构建，不再依赖上游模块仓库的可达性；各依赖的许可证文件随源码保留在 `vendor/` 中。 / Go dependencies (including `github.com/Autumn-27/norma v0.4.3`) are vendored under `vendor/` via `go mod vendor`, so the project builds offline with `go build -mod=vendor ./...` without depending on the upstream module repository; each dependency's license files remain in `vendor/`.
- 本仓库与 Autumn-27、RuoJi6 及 ChainReactors 无隶属关系，仅为遵循 AGPL-3.0 的副本分发。 / This repository is not affiliated with Autumn-27, RuoJi6, or ChainReactors; it is a redistributed copy complying with AGPL-3.0.
