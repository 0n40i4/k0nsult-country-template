# CLAIMS.md — public claim register (k0nsult-country-template)

Generated from [`k0nsult-tools/docs/CLAIMS-TEMPLATE.md`](https://github.com/0n40i4/k0nsult-tools/blob/master/docs/CLAIMS-TEMPLATE.md)
(OSS-0-06). This repo is a **scaffold**, not a running instance — most rows here are
correctly NARRACJA/ROADMAP-shaped, which is the expected, honest state for a template.

| id | statement | class | proof_ref / roadmap_ref | repo_status_ref | verified_at |
|---|---|---|---|---|---|
| `clm-0001` | This repo is a scaffold for instantiating the K0NSULT per-country transparency layer in any jurisdiction; no country-specific facts are asserted here. | NARRACJA | — (design-intent statement about a template; nothing in a template is itself a verifiable fact about a country) | — | 2026-08-02 |
| `clm-0002` | Every template file uses a `{{PLACEHOLDER}}` token convention and none render country-specific claims until forked and filled in. | DOWOD | `grep -R -o '{{[A-Z_0-9]*}}' surfaces/` returns non-empty on this un-forked repo (by design — README.md's own instantiation step 2 requires this grep to come back EMPTY only after a fork fills placeholders) | — | 2026-08-02 |
| `clm-0003` | The working reference this template abstracts from is `k0nsult-country-pl` (Poland). | DOWOD | `README.md`:4 + sibling repo `../k0nsult-country-pl` present in the same `K0NSULT-OSS` checkout | — | 2026-08-02 |
| `clm-0004` | Instantiating this template into a real country layer requires sourcing real regulator/authority data; a row without a resolvable source must be GAP, never DOWOD. | DOWOD (as a rule, not as an instance) | `README.md`:48 ("A row without a resolvable source is **GAP**, never DOWÓD") — the rule itself is verifiable text in this repo; no instance exists here to check against it | — | 2026-08-02 |
| `clm-0005` | This repo's own status is ROADMAP (nothing runs; it exists to be forked). | GAP | `OSS-1-04` proposes `x-k0nsult.status = ROADMAP` (`generator.config.yml` in `k0nsult-eu-shield` already records this); writing it into `publiccode.yml` is Fala 1, WYMAGA_ACK: TAK — not yet applied | `k0nsult-country-template#x-k0nsult.status` | 2026-08-02 |

## Placeholder row (copy for new claims)

| id | statement | class | proof_ref / roadmap_ref | repo_status_ref | verified_at |
|---|---|---|---|---|---|
| `clm-00NN` | *(exact claim text)* | *(DOWOD\|GAP\|NARRACJA)* | *(ref, or "—" if NARRACJA)* | *(optional, or "—")* | *(YYYY-MM-DD)* |

| clm-0006 | GAP | `publiccode.yml` (x-k0nsult.manifest.hash / sbom.hash) wskazuje na hash `sbom.json` sprzed regeneracji w tym PR — po merge będzie niezgodny mimo deklaracji `evidence_class: DOWOD`. Generator `gen-publiccode.mjs` nie istnieje w żadnym dostępnym repo (sprawdzone: to repo, k0nsult-tools) — nie da się przeliczyć bez fabrykacji. Wymaga ręcznej naprawy przez kogoś z dostępem do generatora, albo świadomego obniżenia evidence_class do czasu naprawy. | recenzja Fala 4, 2026-08-16 |
