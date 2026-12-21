# MITOW License v1.0 (`LicenseRef-MITOW-1.0`)

English | [简体中文](README.zh-CN.md)

**MITOW (MIT-Style Open-Weight License)** gives everyone standard MIT rights for software, commercial applications, closed-source SaaS, and AI-assisted coding, while restricting machine learning training on the work and its AI interaction traces to trainers who publish open weights without anti-ML restrictions.

Canonical license text: [MITOW-1.0.txt](MITOW-1.0.txt)

## What MITOW-1.0 Solves

Standard permissive licenses (MIT, Apache-2.0) allow closed-weight labs to scrape repositories or ingest coding-agent interaction logs into API-only models whose terms often prohibit downstream ML use. AGPL-3.0 does not clearly reach neural weights or model APIs, and RAIL or non-commercial licenses break ordinary commercial software reuse.

MITOW-1.0 separates software freedom from model training:

- Ordinary software and commercial use stays MIT-equivalent, including closed-source products and SaaS.
- Developers can safely use any AI coding assistant on MITOW-licensed code; liability for unauthorized training rests solely with the model trainer.
- Model trainers who train on the work, its AI interaction traces, or synthetic data derived from either must publish complete open weights and artifacts within 30 days of external distribution or API/service availability, under terms that do not restrict downstream ML tasks.
- Purely internal R&D and evaluation that never serve external users or publish synthetic datasets do not trigger release.

## Comparison

| Dimension | MIT | AGPL-3.0 | RAIL / Non-Commercial | MITOW-1.0 |
| --- | --- | --- | --- | --- |
| Software commercial use | Permitted | Permitted (copyleft) | Restricted | Permitted (MIT-equivalent) |
| Closed-source SaaS | Permitted | Source disclosure required | Varies / restricted | Permitted |
| AI coding assistant safe harbor | Unspecified | Unspecified | Unspecified | Explicit developer safe harbor |
| Closed-weight corpus / trajectory training | Permitted | Ambiguous on weights & APIs | Often restricted or unclear on traces | Not permitted; requires open weights within 30 days of external availability |
| Anti-ML downstream bans on trained models | Allowed | Not addressed | Not addressed | Prohibited for open weights released under Section 2(b) |

## 60-Second Adoption

### 1. Add `LICENSE`

Copy [MITOW-1.0.txt](MITOW-1.0.txt) to `LICENSE` at the root of your repository and replace `[YEAR]` and `[COPYRIGHT HOLDER]`.

```sh
curl -fsSL https://raw.githubusercontent.com/Q3yp/mitow/v1.0.0/MITOW-1.0.txt -o LICENSE
```

### 2. Declare `LicenseRef-MITOW-1.0` in Package Metadata

`package.json`:

```json
{
  "license": "LicenseRef-MITOW-1.0"
}
```

`pyproject.toml` (PEP 639):

```toml
[project]
license = "LicenseRef-MITOW-1.0"
license-files = ["LICENSE"]
```

`Cargo.toml`:

```toml
[package]
license = "LicenseRef-MITOW-1.0"
license-file = "LICENSE"
```

If a registry enforces a strict built-in SPDX list at publish time (for example, `crates.io` or `npm`), keep `LICENSE` in the package and use the registry's fallback syntax (`license-file = "LICENSE"` without `license` on crates.io, or `"SEE LICENSE IN LICENSE"` on npm) while retaining the SPDX header in files.

### 3. Tag AI Context Files and Source Headers

Copy [templates/HEADER.txt](templates/HEADER.txt) to the top of `AGENTS.md`, `CLAUDE.md`, or key source files so coding-agent transcripts carry the notice in-band:

```text
SPDX-License-Identifier: LicenseRef-MITOW-1.0
TDM-Reservation: 1
MITOW-Training-Notice: No closed-weight training on this work or its AI interaction traces; non-training AI coding use is permitted (https://github.com/Q3yp/mitow).
```

Wrap the three lines in your language's comment syntax for source files, or place them inside YAML frontmatter (`---`) at the top of `AGENTS.md` / `CLAUDE.md` (as dogfooded in this repository's [AGENTS.md](AGENTS.md)).

### 4. Publish `/.well-known/tdmrep.json` (Websites & Docs)

If you host documentation, datasets, or web assets, copy [templates/tdmrep.json](templates/tdmrep.json) to `/.well-known/tdmrep.json` and point `tdm-policy` to your repository's `LICENSE`:

```json
[
  {
    "location": "/",
    "tdm-reservation": 1,
    "tdm-policy": "https://example.com/LICENSE"
  }
]
```

## FAQ

### Does using Claude, ChatGPT, Codex, Copilot, or Cursor on a MITOW repository violate the license?

No. Section 1 explicitly grants permission to read, index, and process the Material with any automated or AI tool for inference or development assistance. It also states that intermediate users have no authority to sublicense Model Training rights through third-party Terms of Service or telemetry defaults, and never breach MITOW if a tool vendor unauthorizedly retains or trains on the interaction data. All Model Training obligations and liability sit exclusively with the Model Trainer under Section 2.

### How do in-band trajectory tagging and SPDX compliance pipelines work in practice?

License text cannot technically block an operator who ignores it. In practice, frontier labs and data vendors run automated ingestion and compliance filters over scraped repositories and logged agent traces to avoid copyright and TDM opt-out liability (especially under EU DSM Directive Article 4(3) and enterprise audit regimes). Placing `SPDX-License-Identifier: LicenseRef-MITOW-1.0`, `TDM-Reservation: 1`, and `MITOW-Training-Notice` in `LICENSE`, `.well-known/tdmrep.json`, and `AGENTS.md` / `CLAUDE.md` ensures both static crawlers and trajectory ingestion pipelines receive machine-readable opt-out signals and direct actual notice that the user could not authorize closed-weight training.

### Is MITOW-1.0 an OSI-approved Open Source license?

No. The Open Source Definition (clause 6) prohibits restrictions on fields of endeavor. Because MITOW-1.0 conditions closed-weight model training on open-weight reciprocity, it is an **Open-Weight Reciprocal / Source-Available** license rather than an OSI-approved Open Source license. That is why its SPDX identifier uses the custom namespace `LicenseRef-MITOW-1.0`.

### When does the 30-day open-weight release trigger apply?

Only when a Trained Model is first distributed to a third party or made externally accessible through an API, product, hosted service, or external outputs. Purely internal research, training runs, and evaluation that stay inside an organization and do not serve external requests or publish derived synthetic datasets do not trigger Section 2.

### Can I copy and modify `MITOW-1.0.txt` for my own project?

Yes. The [LICENSE](LICENSE) file in this repository includes an explicit License Text Reuse Grant allowing anyone to copy `MITOW-1.0.txt`, fill in the year and copyright holder, and apply it to their own works without restriction. If you change the legal terms themselves, rename the license so it is not confused with `LicenseRef-MITOW-1.0`.

## Repository Contents

- [MITOW-1.0.txt](MITOW-1.0.txt) — Canonical drop-in license template.
- [LICENSE](LICENSE) — License for this repository, with an explicit reuse grant for `MITOW-1.0.txt`.
- [templates/HEADER.txt](templates/HEADER.txt) — 3-line in-band notice for `AGENTS.md`, `CLAUDE.md`, and source files.
- [templates/tdmrep.json](templates/tdmrep.json) — W3C TDM Reservation Protocol template.
- [.well-known/tdmrep.json](.well-known/tdmrep.json) & [AGENTS.md](AGENTS.md) — Dogfooded setup for this repository.
