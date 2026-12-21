# MITOW License v1.0（`LicenseRef-MITOW-1.0`）

[English](README.md) | 简体中文

**MITOW（MIT-Style Open-Weight License，类 MIT 开源权重许可证）** 为普通软件开发、商业闭源产品、托管 SaaS 和 AI 辅助编程保留与 MIT 同等的完全自由，同时仅对使用本作品或其 AI 交互轨迹进行模型训练的**模型训练方**施加开源权重互惠条件。

规范许可证全文：[MITOW-1.0.txt](MITOW-1.0.txt)

## MITOW-1.0 解决什么问题

常规宽松许可证（MIT、Apache-2.0）允许闭源模型厂商直接抓取仓库代码，或通过编程助手的交互日志收集轨迹数据，训练出仅提供 API 的闭源模型，甚至在服务条款中反过来禁止下游用户将其输出用于机器学习任务。AGPL-3.0 难以明确触发于神经网络权重与模型 API，而 RAIL 或非商业许可证则会破坏正常的商业软件复用。

MITOW-1.0 将软件使用自由与模型训练权利分开处理：

- 常规软件使用与商业用途保持与 MIT 等效的宽松授权，允许闭源商用与托管 SaaS。
- 开发者可放心使用任意 AI 编程工具阅读和辅助开发 MITOW 作品；即使工具厂商擅自留存或训练交互数据，开发者也不违约，责任完全由模型训练方承担。
- 模型训练方若使用本作品、其 AI 交互轨迹或由此派生的合成数据进行训练，必须在模型首次对外分发或通过 API、产品、托管服务或外部输出对外提供后的 30 天内，公开完整最终权重及推理/微调所需构件，且不得附加禁止机器学习任务的领域限制。
- 仅限组织内部开展的研究与评估，只要不对外分发、不对外提供 API 或服务、不公开派生合成数据集，就不触发权重开源义务。

## 许可证对比

| 维度 | MIT | AGPL-3.0 | RAIL / 非商业许可 | MITOW-1.0 |
| --- | --- | --- | --- | --- |
| 软件商业使用 | 允许 | 允许（需强传染开源） | 受限 | 允许（与 MIT 等效） |
| 闭源 SaaS 服务 | 允许 | 需公开源码 | 视条款而定 / 受限 | 允许 |
| AI 编程助手安全港 | 未规定 | 未规定 | 未规定 | 明确提供开发者安全港 |
| 闭源语料 / 交互轨迹训练 | 允许 | 对权重与 API 边界模糊 | 常受限或未覆盖轨迹 | 未授权；对外提供后 30 天内必须开源权重 |
| 对训练模型施加反 ML 下游限制 | 允许 | 未涉及 | 未涉及 | 第 2(b) 条明确禁止 |

## 60 秒接入指南

### 1. 添加 `LICENSE`

将 [MITOW-1.0.txt](MITOW-1.0.txt) 复制到仓库根目录并命名为 `LICENSE`，替换 `[YEAR]` 与 `[COPYRIGHT HOLDER]`。

```sh
curl -fsSL https://raw.githubusercontent.com/Q3yp/mitow/v1.0.0/MITOW-1.0.txt -o LICENSE
```

### 2. 在包元数据中声明 `LicenseRef-MITOW-1.0`

`package.json`：

```json
{
  "license": "LicenseRef-MITOW-1.0"
}
```

`pyproject.toml`（PEP 639）：

```toml
[project]
license = "LicenseRef-MITOW-1.0"
license-files = ["LICENSE"]
```

`Cargo.toml`：

```toml
[package]
license = "LicenseRef-MITOW-1.0"
license-file = "LICENSE"
```

如果目标包仓库在发布时强制校检内置 SPDX 列表（例如 `crates.io` 或 `npm`），请保留根目录 `LICENSE` 文件并按该仓库要求使用回退写法（例如 crates.io 仅保留 `license-file = "LICENSE"`，npm 使用 `"SEE LICENSE IN LICENSE"`），同时在源码与上下文文件中保留 SPDX 标识头。

### 3. 为 AI 上下文文件与源码添加带内标记头

将 [templates/HEADER.txt](templates/HEADER.txt) 复制到 `AGENTS.md`、`CLAUDE.md` 或关键源码文件顶部，使编程 Agent 的上下文与交互轨迹自带训练限制声明：

```text
SPDX-License-Identifier: LicenseRef-MITOW-1.0
TDM-Reservation: 1
MITOW-Training-Notice: No closed-weight training on this work or its AI interaction traces; non-training AI coding use is permitted (https://github.com/Q3yp/mitow).
```

在源码文件中按对应语言的注释语法包裹上述三行；在 `AGENTS.md` 或 `CLAUDE.md` 顶部可直接放入 YAML Frontmatter（`---`），参考本仓库自身的 [AGENTS.md](AGENTS.md)。

### 4. 为网站与文档部署 `/.well-known/tdmrep.json`

如果项目同时发布文档站、数据集或网页资产，将 [templates/tdmrep.json](templates/tdmrep.json) 复制为站点根目录下的 `/.well-known/tdmrep.json`，并将 `tdm-policy` 指向项目的 `LICENSE` 地址：

```json
[
  {
    "location": "/",
    "tdm-reservation": 1,
    "tdm-policy": "https://example.com/LICENSE"
  }
]
```

## 常见问题

### 在 MITOW 仓库上使用 Claude、ChatGPT、Codex、Copilot 或 Cursor 会违约吗？

不会。第 1 条明确允许通过任何自动化工具或 AI 系统读取、索引和处理本作品以完成推理或开发辅助，同时明确中间用户无权通过第三方服务条款或默认遥测开关转授模型训练权。即便工具厂商擅自留存或训练这些交互数据，使用工具的开发者也不构成违约，所有模型训练义务与法律责任仅归属于第 2 条定义的模型训练方。

### 带内轨迹标记和 SPDX 合规管线在现实中如何起作用？

许可证文本本身无法在技术上拦住蓄意无视条款的抓取者。但在现实工程中，头部模型厂商与数据供应商普遍部署了自动化的许可证扫描、TDM 选择退出识别和企业合规过滤管线，以规避版权及欧盟 DSM 指令第 4(3) 条等法定例外之外的侵权风险。将 `SPDX-License-Identifier: LicenseRef-MITOW-1.0`、`TDM-Reservation: 1` 和 `MITOW-Training-Notice` 同时放入 `LICENSE`、`.well-known/tdmrep.json` 以及 `AGENTS.md` / `CLAUDE.md`，能让静态语料爬虫与 Agent 轨迹清洗管线直接收到机器可读的退出信号与实际通知，消除“中间用户已通过服务条款授权训练”的合理推诿空间。

### MITOW-1.0 是 OSI 认证的开源许可证吗？

不是。开源定义（OSD）第 6 条禁止对使用领域施加限制。MITOW-1.0 对闭源模型训练附加了开源权重互惠条件，因此属于**开源权重互惠 / 源码可用（Open-Weight Reciprocal / Source-Available）**许可证，而非 OSI 认证许可证。这也是其 SPDX 标识采用自定义命名空间 `LicenseRef-MITOW-1.0` 的原因。

### 30 天开源权重义务何时触发？

仅当受训模型首次向第三方分发，或通过 API、产品、托管服务或外部输出向第三方提供访问时才开始计算 30 天期限。仅在组织内部进行的模型训练、研究与评估，只要不对外分发、不对外提供服务、也不发布由其生成的公开合成数据集，就不会触发第 2 条。

### 我可以直接复制 `MITOW-1.0.txt` 用在自己的项目里吗？

可以。本仓库 [LICENSE](LICENSE) 顶部的许可证文本复用授权（License Text Reuse Grant）明确允许任何人无限制地复制、填写年份与版权人并将 `MITOW-1.0.txt` 应用于自己的作品。如果你修改了其中的法律条款，请另起许可证名称，不要继续使用 `LicenseRef-MITOW-1.0`。

## 仓库文件

- [MITOW-1.0.txt](MITOW-1.0.txt) — 可直接复制使用的规范许可证模板。
- [LICENSE](LICENSE) — 本仓库许可证，顶部附带 `MITOW-1.0.txt` 的明确复用授权。
- [templates/HEADER.txt](templates/HEADER.txt) — 适用于 `AGENTS.md`、`CLAUDE.md` 与源码文件头的 3 行带内标记。
- [templates/tdmrep.json](templates/tdmrep.json) — W3C TDM 保留协议模板。
- [.well-known/tdmrep.json](.well-known/tdmrep.json) 与 [AGENTS.md](AGENTS.md) — 本仓库自身的接入示范。
