# Parity

**The cloud for computational and physical science.**

Compute and physical lab execution for modern science. Run models, order real experiments, get structured data back. Starting with proteins.

---

### Platform

| Product | URL | What It Does |
| :--- | :--- | :--- |
| **Parity Compute** | [compute.paritysci.com](https://compute.paritysci.com) | Pay-as-you-go REST API & Workbench for **55 verified scientific AI models** (Boltz-2, Chai-1, Protenix, AlphaFold2, RFD4-Proteina, LigandMPNN, DiffDock, AutoDock Vina, Evo 2, MatterGen, and more) with Managed MSA and free reference data APIs (UniProt, RCSB PDB, AlphaFold DB). |
| **Parity Lab** | [lab.paritysci.com](https://lab.paritysci.com) | Managed execution for **4 fixed-scope physical lab assays** (protein expression, binding & kinetics via Octet BLI, developability/nanoDSF, and enzyme activity) — with standardized PDF reports, 4-table CSV exports, BLI sensorgrams, and nanoDSF curves. |
| **Parity MCP** | `https://mcp.paritysci.com` | Single-URL Streamable HTTP MCP gateway exposing **33 namespaced tools** (9 zero-auth, 24 OAuth 2.1 + PKCE) across Reference Data, Compute, and Lab under one connection. |

---

### Quick Start

Connect Claude, Cursor, or VS Code to Parity in one command:

```bash
claude mcp add --transport http parity https://mcp.paritysci.com
```

Or explore runnable Python, TypeScript, and MCP starter workflows in [**`paritysci/parity-examples`**](https://github.com/paritysci/parity-examples):

```bash
git clone https://github.com/paritysci/parity-examples.git
cd parity-examples
export PARITY_COMPUTE_API_KEY="pc_live_..."
python3 python/02_boltz2_structure_prediction.py   # Estimate, run, and download a Boltz-2 job
```

See the repository for free zero-key reference data lookups (UniProt, RCSB PDB, AlphaFold DB) and end-to-end protein-design-to-lab workflows.

---

### Links

- **Website:** [www.paritysci.com](https://www.paritysci.com)
- **Solutions:** [Antibody Discovery](https://www.paritysci.com/solutions/antibody-discovery) · [Enzyme Engineering](https://www.paritysci.com/solutions/enzyme-engineering) · [AI Agents for Science](https://www.paritysci.com/solutions/ai-agents-for-science)
- **Trust & Security:** [www.paritysci.com/security](https://www.paritysci.com/security)
- **Socials:** [LinkedIn](https://www.linkedin.com/company/paritysci) · [X (@paritysci)](https://x.com/paritysci) · [Hugging Face](https://huggingface.co/paritysci) · [Crunchbase](https://www.crunchbase.com/organization/parity-4420)
- **Contact:** [hello@paritysci.com](mailto:hello@paritysci.com)
