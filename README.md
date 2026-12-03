# De novo binder design against TROP2

Target preparation, epitope analysis and RFdiffusion3 (RFD3) input generation for de novo
mini-binders against human TROP2 (TACSTD2), using the
[RosettaCommons Foundry](https://github.com/RosettaCommons/foundry) RFD3 pipeline.

Two epitopes are targeted, chosen because they are the regions recognised by well-characterised
anti-TROP2 antibodies:

| Epitope | Residue range (chain A) | Hotspots | Nearest N-glycosylation site |
|---|---|---|---|
| RS7   | 237-252 | R245, R247, E249 | N168 |
| PrE11 | 34-72   | D47, P49, R52    | N33  |

Structure: PDB [7PEE](https://www.rcsb.org/structure/7PEE), chain A (extracellular domain).

## What is in here

```
TROP2_target_analysis.ipynb           target preparation and epitope characterisation
TROP2_RFD3_setup_and_first_run.ipynb  RFD3 input generation and first design run
TROP2_design/
  structures/      7PEE.pdb, protein-only chain A, candidate A-D dimer
  results/         SASA/RSA, hotspot distances, dimer burial, glycan proximity (CSV)
  foundry_inputs/  RFD3 JSON specifications + project metadata
  rfd3_outputs/    generated backbones (empty - see status below)
```

### 1. Target preparation and epitope analysis

`TROP2_target_analysis.ipynb` downloads 7PEE, strips waters, ligands and glycans, and exports
protein-only chain A plus the candidate A-D dimer. It then characterises both epitopes:

- **Solvent accessibility** - Shrake-Rupley SASA on the complete isolated chain, with relative
  accessibility (RSA) against the Tien et al. maximum-ASA reference. All six hotspots have
  RSA between 0.38 and 0.71, so none of them is buried.
- **Hotspot geometry** - pairwise CA distances within each triplet are 5.2-6.7 A, a spacing
  compatible with a single binder interface rather than three separate patches.
- **Oligomeric state** - SASA of each hotspot is recomputed in the A-D dimer. No hotspot loses
  any accessible surface and the closest heavy atom to chain D is 12.6 A away, so if A-D is the
  biological assembly it does not occlude either epitope.
- **Glycan proximity** - distance from each hotspot to the ND2 atom of the nearest N-linked
  sequon. R247 sits 5.4 A from N168, which is close enough that a glycan could interfere with a
  binder designed on that hotspot.

Everything is exported as CSV plus a metadata JSON, and the epitopes are rendered interactively
with py3Dmol.

### 2. RFD3 input generation

`TROP2_RFD3_setup_and_first_run.ipynb` turns that analysis into two RFD3 `protein_binder_design`
specifications. Each requests an 80-residue binder against the full chain A contig
(`80-80,/0,A32-268`) with `infer_ori_strategy: hotspots`, and selects one atom per hotspot to
orient the diffusion - a side-chain tip atom in each case (CZ for arginine, OE1/OD1 for the
acidic residues, CG for proline). The notebook also verifies that the `rfd3` executable and
checkpoint are present and prints the exact command, rather than launching inference from
Jupyter by default.

## Status

Target analysis and input generation are complete and reproducible. **No backbones have been
generated yet** - RFD3 inference is the next step, and is being run on limited local hardware
(8 GB Mac), so `rfd3_outputs/` is empty.

Planned next steps: generate backbones for both epitopes, sequence-design them with ProteinMPNN,
filter by AlphaFold2 re-prediction (pAE interaction, pLDDT, RMSD to the designed backbone), and
compare the two epitopes.

## Context

This is the TROP2 arm of a project on de novo binders for metastatic triple-negative breast
cancer (BIOENG-320, EPFL). The wider aim is an Ad5-based oncolytic adenovirus carrying a
single-chain IL-12 cassette under a tumour-biased promoter, with the capsid retargeted by de
novo binders against three TNBC-associated receptors - TROP2, DSG2 and LIV1 - in an OR-gate
logic, so that heterogeneous metastases can be reached even when any one receptor is absent.

The LIV1 arm was attempted first, with BindCraft against an AlphaFold model of the LIV1
extracellular domain. It produced no usable binder. Across three target definitions the
accepted designs clashed with neighbouring extracellular or transmembrane structure, and none
made a clean contact with the intended residues - the most stable design by i_pAE, i_pTM, loss
and pLDDT sat more than 10 A away from them, so its contacts were incidental rather than a
designed interface. Two things drove that: no hotspot for LIV1 is documented in the literature,
and most of its extracellular domain is predicted at pLDDT below 50, which leaves very little
surface that can honestly be targeted.

TROP2 was picked next partly for the opposite reasons. There is an experimental structure, and
two antibody epitopes (RS7 and PrE11) that give defensible hotspots instead of guessed ones -
which is what the analysis in this repository is for.

## Reproducing

```bash
pip install biopython numpy pandas scipy matplotlib py3Dmol
jupyter lab
```

Run `TROP2_target_analysis.ipynb` first: it downloads 7PEE and writes the structures the second
notebook reads. RFD3 itself comes from Foundry and needs its own installation and model
checkpoint.

The absolute paths inside `foundry_inputs/*.json` are as generated on the machine used for the
analysis; re-running the notebooks rewrites them.

## Caveats

- Hotspot choices are provisional. They were selected from the published RS7 and PrE11 epitope
  ranges and filtered on accessibility, not from co-crystal contact maps.
- N120 and N208 are engineered Q substitutions in 7PEE, so glycan proximity at those positions
  is not assessed.
- The A-D dimer has not been confirmed as the biological assembly; zero SASA loss means no
  calculated burial, not guaranteed accessibility in vivo.

## Author

Giovanni Tamo - MSc Life Sciences Engineering, EPFL.
