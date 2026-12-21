# Project 1 — Structure-Based Virtual Screening & Interaction-Filtered Hit Selection against NDM-1

## Target protein and reference ligand

- **Target:** New Delhi metallo-β-lactamase 1 (**NDM-1**, UniProt `C7C422`)
- **Structure:** PDB **9R0X**, chain **B**, X-ray structure (`1.13 Å`)
- **Receptor:** Residues `43–270` (`228` residues, `1,698` protein heavy atoms) with **two catalytic Zn²⁺ ions** (`ZN B301`, `ZN B302`) retained
- **Reference ligand:** **A1JCJ** (`N-(3-chlorophenyl)-2-sulfanyl-ethanamide`), co-crystallised in 9R0X (`S10` bridging both zincs at `2.30 Å` and `2.29 Å`)
- **Key binding-site anchors:** **His250** (π-stacking) and catalytic **Zn301 / Zn302** coordination (with **Phe70**, **Val73**, **Ala74**, **Asp124**, **Leu218**)

---

## Workflow


| Folder | Workflow step | Result / status |
|---|---|---|
| `01_receptor_and_ligand` | Prepare 9R0X chain B + reference ligand A1JCJ | ✓ `2,066`-atom receptor PDBQT (`net charge −2.000`; `His120/189/250 HID`, `His122 HIE`, `Cys208 CYM`, `His133` flipped); `569` waters, `SO4`, `Cl` removed; `A1JCJ` prepared as bridging thiolate (`19` atoms, charge `−1`) |
| `02_self_dock_ligrmsd` | Self-docking validation (`CalcRMS` LigRMSD) | ✗ Top-ranked pose `6.12 Å` (ETKDG) / `6.04 Å` (crystal) — fails the `≤ 2.0 Å` rank-1 criterion (`S–Zn = 4.52 / 5.39 Å`). Correct pose appears at rank 2 (`1.66 / 1.65 Å`, `S–Zn = 3.80 / 3.65 Å`, no Zn contact), confirming Vina scores cannot be used alone to rank |
| `03_known_actives` | Curate known NDM-1 inhibitors from ChEMBL | ✓ `2,251` raw `IC50` records → `2,171` ML-ready molecules (`1,920` active, `251` inactive, `0` unit failures) |
| `04_decoys` | Generate property-matched DeepCoy decoys | ✓ `100` active SMILES → `5,000` decoys (`50` per active) |
| `05_retrospective_docking` | Retrospective docking benchmark (`94` actives vs `4,374` decoys) | ✓ `4,610` inputs (`100` actives + `4,510` decoys) → `4,468` docked PDBQTs; Vina raw `ROC-AUC = 0.7122`, **`EF 1% = 0.00`** (best active at rank `105`), motivating 3D interaction filtering |
| `06_retrospective_plip` | Retrospective rank-1 PLIP interaction enrichment | ✓ `1,422` benchmark poses → rank-1 comparison (`94` actives vs `483` decoys); **`His250 π-stacking` `3.85×`** (`73.4%` vs `19.0%`), `Ala74` H-bond `3.21×` |
| `07_qsar_models` | Train & validate Task A (`pIC50` RF) and Task B (HTS hit RF) | ✓ **Task A:** `2,170` ChEMBL molecules (`950` scaffolds), 5-fold scaffold CV `RMSE = 0.572`, `R² = 0.868`, `Spearman = 0.907` (AD cut `Tanimoto ≥ 0.40`). **Task B:** `42,935` Thomas 2022 ChemDiv HTS compounds (`581` hits, `1.353%`), test `ROC-AUC = 0.7940`, `PR-AUC = 0.1511` |
| `08_library_screen` | Assemble commercial ChemDiv + PubChem libraries & score | ✓ ChemDiv CA-II + MMP decks (`13,598 → 7,879` clean, only `63` [0.8%] in Task A AD) + `150`-seed PubChem expansion (`10,155 → 8,928` novel, `3,920` [43.9%] in AD) = **`16,807` pooled** (`3,983` in domain) |
| `09_simsearch` | Active-similarity & novelty window (`ECFP4 0.40–0.80`) | ✓ `16,807 → 3,671` (`3,665` PubChem + `6` ChemDiv; removed `12,905` out-of-domain `< 0.40` & `231` rediscoveries `≥ 0.80`) |
| `10_admet_tox` | Active-calibrated (`p5–p95`) ADMET + PAINS filters | ✓ `3,671 → 1,742 → 1,723` (`1,723` PubChem, `0` ChemDiv; `427` carried Brenk flags recorded as warnings) |
| `11_silicotox` | SilicoTox LightGBM toxicity screen | ✓ `1,723 → 1,663` low concern (`59` moderate + `1` toxic removed; tracked outside-AD rate) |
| `12_sa_filter` | Calibrated synthetic accessibility (`2.593–4.122`) & stereo deduplication | ✓ `1,663 → 1,425 → 1,278` unique 2D structures |
| `13_cluster_select` | Chemotype-preserving centroid selection before docking | ✓ `1,278 → 697` centroids (all `555` Bemis–Murcko scaffolds & `542` Butina clusters at `0.70` preserved) |
| `14_docking_prep` | Ionisation (`pH 7.4`) & 3D/PDBQT preparation for docking | ✓ `697` candidates + `100` in-run active controls = `797` PDBQTs |
| `15_production_docking` | Production AutoDock Vina docking (`20×20×20 Å`, exhaustiveness `8`) | ✓ `797` docked poses (`697` candidates + `100` controls, `0` missing; candidate median `−7.500 kcal/mol`) |
| `16_plip_filter` | Rank-1 PLIP (`v3.0.1`) interaction profiling & mechanistic gate | ✓ `697 → 490` (`His250 π-stacking`) → **`199`** (`+ Zn301/Zn302` coordination, `32%` control recall) → **`163`** after protonation validity audit |
| `17_md_candidates` | Final diverse MD panel selection & 3D PLIP complexes | ✓ `163 → 3` (`CID135311143`, `CID155089301`, `CID158713154`; max pairwise ECFP4 `0.308` ionised / `0.314` neutral) |
| `18_md_charmmgui` | Co-crystal reference complex assembly for CHARMM-GUI | ✓ `9R0X` chain B + `A1JCJ` setup and protonation audit |
| `19_md_complexes` | Top-3 candidate `CHARMM36` / `CGenFF` MD system builds | ✓ `3` candidates × `2` replicas (`R1`, `R2` GROMACS inputs & topologies) |
| `20_md_co_crystal_inputs` | Co-crystal `9R0X` MD & FEP `CHARMM36` build inputs | ✓ `9R0X_R1`, `9R0X_R2`, and `FEP_input_pr1/` |
| `21_md_results_and_plots` | Production MD (`4 × 2 × 100 ns = 800 ns`, GROMACS `2024.3`) | ✓ All `8` trajectories stable (mean backbone RMSD `0.131–0.192 nm`); `.xvg`/`.dat`, `summary_statistics.csv`, and RMSD/RMSF/Rg/SASA/H-bond/PCA/DCCM/FEL figures |
| `22_FEP` | Alchemical van der Waals FEP (`20` λ windows, GROMACS `2023.3` BAR) | ✓ Complex-leg vdW `ΔG`: `CID155089301` (`−46.22 ± 1.24 kJ/mol`), `CID135311143` (`−29.44 ± 1.25 kJ/mol`), `CID158713154` (`−22.76 ± 3.06 kJ/mol`), `9R0X` (`+14.76 ± 0.43 kJ/mol`) |
| `23_MMGBSA` | MM/GBSA binding free-energy analysis (`2,000` frames/rep, `gmx_MMPBSA 1.7.1`) | ✓ All `8` replicates complete; same relative ranking as FEP (`CID155089301 −12.11` > `CID135311143 −9.47` > `CID158713154 −8.97` > `9R0X −0.80 kcal/mol`) |

---

## Main screening funnel

| Stage | In | Out | Removed |
|---|---:|---:|---:|
| Pooled library (ChemDiv `7,879` + PubChem expansion `8,928`) | 16,807 | 16,807 | — |
| ECFP4 Tanimoto `0.40–0.80` to `1,918` known actives | 16,807 | 3,671 | 13,136 (`12,905` < 0.40; `231` ≥ 0.80) |
| Active-calibrated ADMET windows (`p5–p95`) | 3,671 | 1,742 | 1,929 |
| PAINS alert removal (Brenk retained as flag) | 1,742 | 1,723 | 19 (`0` ChemDiv remain) |
| SilicoTox LightGBM toxicity screen | 1,723 | 1,663 | 60 (`59` moderate + `1` toxic) |
| Synthetic accessibility (`2.593–4.122`) | 1,663 | 1,425 | 238 (`231` > 4.122; `7` < 2.593) |
| Stereochemical deduplication | 1,425 | 1,278 | 147 |
| Chemotype-preserving centroid selection (`555` scaffolds / `542` clusters) | 1,278 | 697 | 581 |
| Rank-1 PLIP `His250` π-stacking | 697 | 490 | 207 |
| Rank-1 PLIP `Zn301` or `Zn302` coordination | 490 | 199 | 291 |
| Protonation chemical-validity audit (`S–[NH3+]` / `[N+]–[N+]`) | 199 | 163 | 36 |
| Diverse mechanistic MD panel selection | 163 | 3 | 160 |

Overall: **16,807 → 3** (`0` ChemDiv compounds survived ADMET; all `3` final candidates derive from PubChem similarity expansion around NDM-1 actives).

---

## Final three candidates

| Compound | MW (Da) | Docked charge (pH 7.4) | Zinc binder | Vina (kcal/mol) | `pred_pIC50` (`pIC50 LCB`) | `MM/GBSA Avg` (kcal/mol) | `FEP vdW ΔG` (kJ/mol) |
|---|---:|---:|---|---:|---:|---:|---:|
| **CID135311143** | 545.58 | `0` (zwitterion)* | Tetrazolate (`Zn302`, `2.44 Å`) | −7.26 | `10.56` (`10.06`) | −9.47 | −29.44 ± 1.25 |
| **CID155089301** | 549.64 | `0` (zwitterion)* | Tetrazolate (`Zn301 2.66 Å`, `Zn302 2.29 Å`) | −7.94 | `9.99` (`9.49`) | −12.11 | −46.22 ± 1.24 |
| **CID158713154** | 467.54 | `+1` | Neutral 1,2,4-triazoline (`Zn301 2.44 Å`, `Zn302 2.94 Å`) | −6.75 | `7.44` (`6.32`) | −8.97 | −22.76 ± 3.06 |
| **9R0X (`A1JCJ`, ref)** | 200.67 | `−1` | Bridging thiolate (`Zn301 2.30 Å`, `Zn302 2.29 Å`) | −4.70 (rank 2) | — | −0.80 | +14.76 ± 0.43 |

