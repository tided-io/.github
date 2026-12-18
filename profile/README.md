<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="TIDED — Discover. Self-heal. Keep agents grounded."/></picture>
</p>

<p align="center">
  <a href="https://github.com/tided-io/tided"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-tided-io-tided.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-tided-io-tided-light.svg"/><img src="./brand/readme/nav-tided-io-tided.svg" alt="tided-io/tided"/></picture></a>&nbsp;
  <a href="https://github.com/tided-io/tided#build-and-quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quick-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quick-start-light.svg"/><img src="./brand/readme/nav-quick-start.svg" alt="Quick Start"/></picture></a>&nbsp;
  <a href="https://github.com/tided-io/tided/blob/main/docs/design/discovery.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-discovery.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-discovery-light.svg"/><img src="./brand/readme/nav-discovery.svg" alt="Discovery"/></picture></a>&nbsp;
  <a href="https://github.com/tided-io/tided/blob/main/docs/user/local-models-and-agents.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-agents-skills.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-agents-skills-light.svg"/><img src="./brand/readme/nav-agents-skills.svg" alt="Agents &amp; Skills"/></picture></a>&nbsp;
  <a href="https://tided.io"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-tided-io.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-tided-io-light.svg"/><img src="./brand/readme/nav-tided-io.svg" alt="tided.io"/></picture></a>
</p>

<p align="center">
  <a href="https://github.com/tided-io/tided">
    <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/feature.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/feature-light.svg"/><img src="./brand/readme/feature.svg" width="100%" alt="A local daemon that keeps every agent's grounding current."/></picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/tided-io/tided"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-tided.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-tided-light.svg"/><img src="./brand/readme/card-tided.svg" width="48.8%" alt="tided-io/tided"/></picture></a>&nbsp;
  <a href="https://github.com/tided-io/tided/blob/main/docs/user/local-models-and-agents.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-agents.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-agents-light.svg"/><img src="./brand/readme/card-agents.svg" width="48.8%" alt="Agents, Skills &amp; Local HF"/></picture></a>
  <br/>
  <a href="https://github.com/tided-io/tided/blob/main/examples/crawler-core-template/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-template.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-template-light.svg"/><img src="./brand/readme/card-template.svg" width="48.8%" alt="Discovery &amp; Core Template"/></picture></a>&nbsp;
  <a href="https://tided.io"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-site.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-site-light.svg"/><img src="./brand/readme/card-site.svg" width="48.8%" alt="tided.io"/></picture></a>
</p>

---
<!-- markframe:end -->

<!-- markframe:block:overview-prose:start -->
<a id="about-tided"></a>
<p align="center">
  <a href="https://github.com/tided-io/tided">
    <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/prose-overview-prose.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/prose-overview-prose-light.svg"/><img src="./brand/readme/prose-overview-prose.svg" width="100%" alt="Why TIDED Exists -- Discover the lowest-noise official surface first, then track only real changes."/></picture>
  </a>
</p>

<details>
<summary>Copy text</summary>

### [§ 01 · Why TIDED Exists](https://github.com/tided-io/tided)

<sub>**OVERVIEW**</sub>

**Discover the lowest-noise official surface first, then track only real changes.**

TIDED sits between changing public web sources and the coding or research agents on your machine. It cracks thin JavaScript shells down to official RSS, sitemaps, and download indexes, recovers moved 404 URLs, and serves deterministic bounded slices over stdio MCP.

Model weights go stale and raw web scrapes blow up context windows. TIDED replaces both with bounded, stamped local truth.

- **Composable discovery** — Start from a BYOK search query, portal URL, or 404 link with atomic probe, surface, relocate, and dig modes.
- **Deterministic escalation** — Export null-honest JSONL signals and robots.txt diagnostics directly into Graphula or your agent's own loop.
- **Stripped-env sandboxing** — Network fetchers and search adapters run in isolated subprocesses without access to $TIDED_HOME or sibling keys.
- **Shared agent truth plane** — Keep one declarative tided.toml fresh across Claude Code, Codex, Antigravity, and local open-weight models.

</details>
<!-- markframe:block:overview-prose:end -->

<!-- markframe:block:pipeline-flow:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-pipeline-flow.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-pipeline-flow-light.svg"/><img src="./brand/readme/diagram-pipeline-flow.svg" width="100%" alt="OPEN DISCOVERY, POLICY &amp; KEEPER PIPELINE -- SEARCH → DISCOVER → GATE → KEEPER + MCP"/></picture>
</p>
<!-- markframe:block:pipeline-flow:end -->

<!-- markframe:block:sec-repos:start -->
<a id="public-repositories"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-repos.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-repos-light.svg"/><img src="./brand/readme/section-sec-repos.svg" width="100%" alt="01 -- Public Repositories"/></picture>
</p>
<!-- markframe:block:sec-repos:end -->

<!-- markframe:block:repos-table:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-repos-table.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-repos-table-light.svg"/><img src="./brand/readme/table-repos-table.svg" width="100%" alt="TABLE 1 — PUBLIC REPOSITORIES UNDER GITHUB.COM/TIDED-IO"/></picture>
</p>

<details>
<summary>Copy as Markdown</summary>

| Repository | Role | Highlights | License |
| :--- | :--- | :--- | ---: |
| `tided-io/tided` | Open-core discovery, keeper & MCP | `discover, gate, sync, mcp, SKILL.md` | Apache-2.0 |
| `tided-io/tided.io` | Public site & polite crawler notice | `tided.io landing page & /bot policy` | Public site |

<sub>TABLE 1 — PUBLIC REPOSITORIES UNDER GITHUB.COM/TIDED-IO</sub>

</details>
<!-- markframe:block:repos-table:end -->

- **[tided-io/tided](https://github.com/tided-io/tided)** — Open-core discovery engine, isolated keeper daemon, read-only stdio MCP server, portable multi-agent `SKILL.md`, and stateless Graphula policy gate (Apache-2.0).
- **[tided-io/tided.io](https://github.com/tided-io/tided.io)** — Public landing site at [tided.io](https://tided.io) and polite crawler identification notice at [tided.io/bot](https://tided.io/bot).

<!-- markframe:block:sec-start:start -->
<a id="quick-start"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-start-light.svg"/><img src="./brand/readme/section-sec-start.svg" width="100%" alt="02 -- Quick Start"/></picture>
</p>
<!-- markframe:block:sec-start:end -->

<!-- markframe:block:quickstart-terminal:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/code-quickstart-terminal.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/code-quickstart-terminal-light.svg"/><img src="./brand/readme/code-quickstart-terminal.svg" width="100%" alt="SESSION 1 — VERIFIED LIVE ON GOVINFO &amp; HOUSE OLRC · EXPAND BELOW TO COPY COMMANDS"/></picture>
</p>

<details>
<summary>Copy runnable commands</summary>

```bash
git clone https://github.com/tided-io/tided.git && cd tided
CGO_ENABLED=0 go build -o ./tided ./cmd/tided
./tided discover -mode surface -emit-toml https://www.govinfo.gov/app/collection/USCODE
./tided discover -mode relocate https://uscode.house.gov/download/download.shtml
./tided sync -once && ./tided mcp
```

</details>
<!-- markframe:block:quickstart-terminal:end -->

<!-- markframe:block:open-posture:start -->
<p align="center">
  <a href="https://tided.io/bot">
    <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/callout-open-posture.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/callout-open-posture-light.svg"/><img src="./brand/readme/callout-open-posture.svg" width="100%" alt="NOTE: Polite by default, verifiable end-to-end"/></picture>
  </a>
</p>
<!-- markframe:block:open-posture:end -->

<!-- markframe:footer:start -->
---

<div align="center">

<sub>Built with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
<!-- markframe:footer:end -->
