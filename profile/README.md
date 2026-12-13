# SPICE Family

> **Add some spice 🫚 to your protein design** — an open-source ecosystem for conditional protein engineering, local-first wet-dry workflows, and graph-native biological discovery.

Maintained by **RedElectricity** · [X @ByronConrad123](https://x.com/ByronConrad123) · [ORCiD](https://orcid.org/0009-0008-4750-0674)

---

## The SPICE Family

**SPICE (Sequence–Protein Interaction under Conditional Environments)** is a modular, interoperable open-source toolchain spanning *in silico* physics-supervised design, desktop wet-lab execution, and graph-native knowledge retrieval:

| Component          | Role                                  | Highlights                                                   | Access                                                       |
| :----------------- | :------------------------------------ | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **`SPICE_GUI`**    | Local-first agentic workbench         | Unifies `Gene Editor` (NEB double digest, 6-frame, Lua scripting), `Protein Workstation`, `Project Hub` (`.spiceproj`), `Lab`, 9 wet-lab `Tools`, and a harness-verified `AI Co-pilot` (Win / macOS / Linux / Android) | [GitHub](https://github.com/SPICE-Protein/SPICE_GUI) · [bio.tools](https://bio.tools/spice_gui) |
| **`SPD`**          | Serverless biological knowledge graph | ORCID-authenticated graph unifying proteins, genes, pathways, plasmids, reagents, and cell lines (STR/HLA); features on-demand upstream federation, journal-style errata/review, Graph DSL (`spd_query`), OpenAPI, and native **MCP** | [Portal](https://d.spicebio.top) · [MCP](https://d-mcp.spicebio.top/mcp) |
| **`model`**        | Conditional protein design model      | Physics-supervised reinforcement learning (`v1.25`, up to `360 aa`, Lineage v2 noise-controlled selection) for folding and stabilizing proteins under extreme pH, temperature, and ionic strength | [GitHub](https://github.com/SPICE-Protein) · [Hugging Face](https://huggingface.co/SPICE-Protein/models) |
| **`spice_engine`** | Fast physics & simulation core        | Lightweight Rust engine (`Engine: ONLINE (3ms)`) powering local structural checks in `SPICE_GUI` and standalone Python workflows via GitHub Actions wheels | [GitHub](https://github.com/SPICE-Protein)                   |

---

## Four Questions Driving Our Research

1. How does a protein fold under varying conditional environments?
2. Does it remain stable when environmental axes are perturbed?
3. How do we restore or redesign stability when structure collapses?
4. Can an AI training loop plug directly into a fast physics engine as its online teacher?

---

## Connect Any AI Agent to SPD (MCP)

SPD exposes a read-only **Model Context Protocol (MCP)** server over Streamable HTTP—giving coding and research agents unified access to structural biology, synthetic biology parts, reagents, and multi-hop `spd_query` graph traversals:

- **Endpoint**: `https://d-mcp.spicebio.top/mcp` (`streamable-http`)
- **Public Tier**: Anonymous clients get immediate read access.
- **Deep Traversal Tier**: Sign in with ORCID at [d.spicebio.top](https://d.spicebio.top), mint a token under **Account (`/me`)**, and pass `Authorization: Bearer spd_...`.

---

## Roadmap

- **Current (`v1.25`)**: Conditional design up to `360 aa` with frozen Lineage v2 noise control; cross-platform `SPICE_GUI` desktop/tablet builds; live `SPD` serverless knowledge graph and public MCP endpoint.
- **Next (`v1.5` → `v2`)**: Scaling sequence capacity toward `1,000 aa` with `EDSAv1` 3D attention, `EVOv1` three-speed evolutionary post-training, and `SPICE Engine v1.6`. Full model weights, datasets, and reproducible benchmark suites will be released alongside their corresponding publications.

---

## Open-Source Commitment & Sponsorship

> *I, RedElectricity, commit to keeping SPICE open-source and actively maintained for the scientific community—because building tools that genuinely help researchers is what matters most.*

All source code, benchmark suites, and model artifacts for each published release will be made openly available upon publication.

As an independent researcher, **compute capacity** remains our main bottleneck for scaling larger architectures and longer-sequence training runs. If you find SPICE useful—or if you represent a **biotech / pharma partner** interested in supporting open protein engineering infrastructure or hardware/compute grants—you can reach out via email or support us through **GitHub Sponsors** on [SPICE-Protein](https://github.com/SPICE-Protein).

- **Async Contact**: Replied daily during **UTC+8 08:00–22:00** (email preferred so I can provide thorough, exact technical answers).
