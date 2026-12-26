# omega-abc

**ABC Conjecture, Szpiro Ratio & Sato–Tate Collider**

## What This Unlocks
Standalone Pure Seeded Omega (OM-2) + Lean 4 verification suite attacking ABC quality bounds, Frey–Szpiro ratios, and Sato–Tate distribution invariants.

> **Honest Scope:** All open conjectures remain explicitly open unless unconditionally proved. Every claim in this repository is scoped strictly to the formally verified Lean 4 theorems, pure seeded `OM-2` witnesses, and hardware/audit receipts archived here.

This repository is a dedicated standalone mirror of the **ABC Conjecture, Szpiro Ratio & Sato–Tate Collider** track from [`omega-principia`](https://interplane.io/drakestapleton/omega-principia), preserving canonical Owl Library of Liberty numbering while making every paper, Lean proof, pure-`.om` source, and receipt directly browsable.

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 2
- **Live Zenodo Publications:** 2
- **Lean 4 Proof Files (`.lean`):** 2
- **Pure Seeded `OM-2` Source Files (`.om`):** 6
- **Tracked Archive Files:** 27

## Archived Papers & Live Zenodo DOIs
| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `abc_frey_szpiro_bsd_collider` | `paper/abc_frey_szpiro_bsd_collider.omp` | [10.5281/zenodo.24729602](https://zenodo.org/records/24729602) |
doi=10.5281/zenodo.24729602
url=https://zenodo.org/records/24729602
| `abc_szpiro_ramanujan_satotate_collider` | `paper/abc_szpiro_ramanujan_satotate_collider.omp` | [10.5281/zenodo.24737236](https://zenodo.org/records/24737236) |

## Reproducing & Verifying Locally
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** [MIT License](LICENSE) for first-party software and bundled docs (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Other items retain their original terms.
