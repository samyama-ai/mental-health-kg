# Mental Health Knowledge Graph

**113,710 nodes. 1,665,153 edges. Four sources in one graph: every US behavioural-health facility and what it offers, the clinicians licensed to practise, the federal shortage designations, and a simulated population to measure coverage against.**

![Mental health demo](demo/mental-health.gif)

> Part of the **Samyama** ecosystem — loaded into and queried via the graph engine at [samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph).
> This repo holds the loader and source-data specifics for the KG.

<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-blue" alt="License"></a>
<a href="https://huggingface.co/datasets/VaidhyaMegha/mental-health-kg"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20dataset-VaidhyaMegha%2Fmental--health--kg-yellow" alt="HuggingFace dataset"></a>

**The graph is published as a dataset** — you do not have to run the ETL to get it:
**[huggingface.co/datasets/VaidhyaMegha/mental-health-kg](https://huggingface.co/datasets/VaidhyaMegha/mental-health-kg)**
(`v1.0`). All 113,710 nodes and 1,665,153 edges as node/edge CSVs, 30 MB.

```python
from datasets import load_dataset
facilities = load_dataset("VaidhyaMegha/mental-health-kg", "facility", revision="v1.0")
```

> ⚠️ **Two things are held back from the published dataset, deliberately.**
> `Provider.licence` and `Provider.licence_state` are **removed** — the snapshot populates
> them for **41,485** real clinicians, and [`DATASET_CARD.md`](DATASET_CARD.md) commits to
> masking licence numbers in any published artifact. For the same reason **no `.sgsnap` is
> shipped**: the snapshot still contains them. Every other field, node and edge is present.
> Rebuild from the ETL here if you need the full graph.

---

We loaded all 17,254 facilities from [FindTreatment.gov](https://findtreatment.gov) into one graph, then asked the question a survivor advocate actually asks:

> *"Where can a survivor of intimate partner violence get trauma counselling, in Spanish, on a sliding fee scale?"*

```cypher
MATCH (f:Facility)-[:OFFERS]->(a:Service),
      (f)-[:OFFERS]->(b:Service),
      (f)-[:OFFERS]->(c:Service)
WHERE a.value = "Clients who have experienced intimate partner violence, domestic violence"
  AND b.value = "Sliding fee scale (fee is based on income and other factors)"
  AND c.value = "Spanish"
RETURN f.name, f.city, f.intake
```

**Named facilities with intake numbers, not one generic hotline.** 6,072 facilities nationally are tagged as serving IPV survivors. Powered by [Samyama Graph](https://github.com/samyama-ai/samyama-graph).

---

## Demo

A narrated walkthrough of the whole graph — **ten questions, ~2 minutes** — built
around the question a survivor actually asks rather than around the schema:
*someone in Vermont needs trauma care after partner violence — is there any, who
do they call, and is anyone licensed to deliver it?* It opens on where the data
came from and how old each source is, and climbs to answers that need all four
sources at once.

Each step shows its Cypher and the latency it took.

```bash
docker rm -f samyama-mh 2>/dev/null                                 # always fresh
docker run -d --name samyama-mh -p 18080:8080 \
  public.ecr.aws/f9f6l5u4/samyama-graph:1.1.0
until curl -sf http://localhost:18080/api/status >/dev/null; do sleep 1; done

# mental-health-full.sgsnap (~15 MB) is a release asset, not in this repo.
# Snapshots ship on the engine repo in the shared kg-snapshots-vN train:
#   github.com/samyama-ai/samyama-graph/releases/download/kg-snapshots-vN/
# NOT YET PUBLISHED — build with the loaders in etl/ and export your own.
curl -X POST http://localhost:18080/api/snapshot/import \
  -F "file=@mental-health-full.sgsnap"                              # ~2.5s

MH_URL=http://localhost:18080 python -m demo.demo
```

Press Enter between steps to pace it yourself; piped or redirected it runs
straight through. See [`demo/README.md`](demo/README.md) for re-recording,
including the four settings that quietly make the result unreadable if set wrong.

> The demo needs a **server**, not the embedded client — it uses plain HTTP and
> no SDK for exactly that reason. PyPI `samyama` 0.6.1 inverts the `OPTIONAL
> MATCH` exclusion, so step 6 would return the 11 facilities that *do* offer the
> excluded service instead of the 127 that do not. See
> [`docs/schema.md`](docs/schema.md).

---

## Schema

```mermaid
graph LR
    subgraph supply["supply · FindTreatment.gov"]
        F("Facility<br/>17,254")
        SV("Service<br/>313")
        SC("ServiceCategory<br/>33")
        L("Language<br/>24")
        FT("FacilityType<br/>2")
    end
    subgraph capacity["capacity · NPPES"]
        PR("Provider<br/>82,978")
        TX("Taxonomy<br/>76")
    end
    subgraph shortage["context · HRSA"]
        SA("ShortageArea<br/>6,420")
        CT("County<br/>3,043")
    end
    subgraph demand["demand · Synthea (synthetic)"]
        PA("Patient<br/>3,500")
        CO("Condition<br/>11")
    end
    S("State<br/>52")
    DS("DataSource<br/>4<br/><i>provenance manifest,<br/>no edges</i>")

    F -- "OFFERS 1,417,479" --> SV
    F -- "SPEAKS 15,740" --> L
    F -- "HAS_TYPE 23,293" --> FT
    F -- "LOCATED_IN 17,254" --> S
    SV -- "IN_CATEGORY 313" --> SC
    PR -- "HAS_TAXONOMY 82,978" --> TX
    PR -- "PRACTICES_IN 82,978" --> S
    S -- "HAS_PROVIDERS 3,329" --> TX
    SA -- "COVERS 7,838" --> CT
    CT -- "IN_STATE 3,023" --> S
    PA -- "HAS_CONDITION 3,918" --> CO
    PA -- "LIVES_IN 3,500" --> S
    PA -- "IN_COUNTY 3,500" --> CT
```

`State` is the hub every source joins on; `County` joins HRSA to the population.

**13 node labels** -- Provider (82,978), Facility (17,254), ShortageArea (6,420),
Patient (3,500), County (3,043), Service (313), Taxonomy (76), State (52),
ServiceCategory (33), Language (24), Condition (11), DataSource (4), FacilityType (2)

`DataSource` is a standalone provenance manifest with no edges: one node per
source, carrying its fetch date, real refresh cadence and caveats, so a `.sgsnap`
explains its own age without this repo travelling alongside it.

**13 edge types** -- OFFERS, PRACTICES_IN, HAS_TAXONOMY, HAS_TYPE, LOCATED_IN, SPEAKS,
COVERS, HAS_CONDITION, LIVES_IN, IN_COUNTY, HAS_PROVIDERS, IN_STATE, IN_CATEGORY

**Data sources** -- all US federal government work, public domain:
[FindTreatment.gov](https://findtreatment.gov) (SAMHSA/BHSIS) for facilities and services;
[NPPES](https://download.cms.gov/nppes/NPI_Files.html) for licensed clinicians;
[HRSA](https://data.hrsa.gov/data/download) for mental-health shortage designations.
Demand is simulated with [Synthea](https://github.com/synthetichealth/synthea) (Apache 2.0) —
**every synthetic node carries `synthetic: true`, and no node anywhere describes a real
person seeking help.** Refresh cadences differ sharply and matter; see
[`docs/schema.md`](docs/schema.md#data-currency).

See [`DATASET_CARD.md`](DATASET_CARD.md) for sources, licences, what is synthetic,
currency and known limitations · [`benchmarks/README.md`](benchmarks/README.md) for
measured performance · [`schema/mental_health_kg.cypher`](schema/mental_health_kg.cypher)
for constraints · [`docs/schema.md`](docs/schema.md) for design decisions.

## Quick Start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e .

python -m etl.download_data          # fetch source data into data/
python -m etl.loader                 # build + load the graph
pytest                               # run tests
```

## MCP

Point an agent at the graph. Tools are generated by `samyama_mcp` from the live
schema — count, traverse and find_connections for all 13 labels and 13 edge
types, plus `schema_info`, `cypher_query` and the graph algorithms — and ten more
are declared in [`mcp_server/config.yaml`](mcp_server/config.yaml) as the
questions the graph exists to answer. **54 tools** against the four-source graph.

```bash
python -m mcp_server.server --url http://localhost:18080 --list-tools   # what it exposes
python -m mcp_server.server --url http://localhost:18080                # serve it
```

Both forms need a reachable server. Most tools are derived from the live schema,
so there is no list to print until the graph can be read.

```json
{"mcpServers": {"mental-health-kg": {
    "command": "python",
    "args": ["-m", "mcp_server.server", "--url", "http://localhost:18080"]}}}
```

The custom tools are the demo's Cypher, so they answer with the same numbers:
`find_referral_excluding` narrows Vermont from 22 facilities to 18, and
`find_facilities_by_language` returns nothing for Spanish in Vermont while
Massachusetts and California both saturate the limit.

> A **server** is required and embedded mode is deliberately not offered: in-process,
> `samyama` 0.6.1 inverts `OPTIONAL MATCH … IS NULL`, so `find_referral_excluding`
> would return precisely the facilities it exists to rule out. Against a server the
> same query is correct. See [`docs/schema.md`](docs/schema.md).

## Structure
```
etl/          # downloaders + graph loaders (one per source)
schema/       # cypher schema / ontology
mcp_server/   # MCP server exposing the KG
demo/         # narrated demo (cast + gif)
benchmarks/   # benchmark.py + measured results
docs/         # design + source notes
DATASET_CARD.md  # sources, licences, limitations
tests/        # pytest
pyproject.toml
```

---
## Links

| | |
|---|---|
| **Published dataset** (licence numbers removed) | **[huggingface.co/datasets/VaidhyaMegha/mental-health-kg](https://huggingface.co/datasets/VaidhyaMegha/mental-health-kg)** |
| Dataset card (sources, licences, limitations) | [`DATASET_CARD.md`](DATASET_CARD.md) |
| Samyama Graph | [github.com/samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph) |
| FindTreatment.gov (SAMHSA) | [findtreatment.gov](https://findtreatment.gov) |
| NPPES NPI Registry (CMS) | [download.cms.gov/nppes](https://download.cms.gov/nppes/NPI_Files.html) |
| HRSA HPSA | [data.hrsa.gov](https://data.hrsa.gov/data/download) |
| Synthea (MITRE) | [github.com/synthetichealth/synthea](https://github.com/synthetichealth/synthea) |

## How to cite

If you use this knowledge graph, cite the release you used. This is release v1.0, published
on Hugging Face at a pinned revision. [`CITATION.cff`](CITATION.cff) carries the same metadata in
machine-readable form, and GitHub's "Cite this repository" button reads it.

```bibtex
@misc{mental_health_kg_2026,
  title        = {{Mental Health Knowledge Graph}},
  author       = {Katineedi, Ajay},
  year         = {2026},
  version      = {1.0},
  publisher    = {Hugging Face},
  howpublished = {\url{https://huggingface.co/datasets/VaidhyaMegha/mental-health-kg/tree/75a3da9a280cc723ff1ee48324dc8d9e4f615a11}},
  note         = {Loader: \url{https://github.com/samyama-ai/mental-health-kg}}
}
```

**DOI: to be added once minted.** Release v1.0 is being deposited on Zenodo with its data
files and a SHA-256 manifest. The DOI goes into this section and into `CITATION.cff` once the
deposit is published; until then, cite the pinned revision above.

Credit the upstream data as well. FindTreatment.gov (SAMHSA), NPPES (CMS) and HRSA HPSA data
are US federal government works. The simulated population was generated with Synthea (The MITRE
Corporation, Apache-2.0).

## License

Apache 2.0 covers the **code** in this repository — see [`LICENSE`](LICENSE). The **data** is a
separate matter, and here it is unusually clean:

| Source | Licence | Redistributable |
|--------|---------|-----------------|
| FindTreatment.gov (SAMHSA), NPPES (CMS), HRSA HPSA | US federal government works — **public domain** | ✅ |
| Synthea (MITRE) | **Apache 2.0** | ✅ |

**No source in this graph restricts redistribution.** Full detail, including fetch dates and
per-source caveats, is in [`DATASET_CARD.md`](DATASET_CARD.md); the graph also carries its own
provenance as `DataSource` nodes.

---
_The graph holds knowledge, resources, policy and provenance — never survivors, sessions or
contact records. The only person-shaped nodes are Synthea's, simulated and flagged as such.
Real clinicians appear because NPPES is a public federal register; their professional licence
numbers are removed from the published dataset._
