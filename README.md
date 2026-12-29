# 20.420 Binder Design Hackathon

Course notebooks for the MIT 20.420 TREM2 binder design hackathon. Teams design protein binders (de novo and scaffold) against TREM2, score them independently, screen them for developability, and assemble a final set of designs for experimental testing by [Adaptyv Bio](https://www.adaptyvbio.com/).

The notebooks are written for [Modal Notebooks](https://modal.com/docs/guide/notebooks), with all GPU work running on Modal.

## The notebooks

Run them in order. Each one reads what the previous one saved to your team's Modal Volume.

| Notebook | What it does |
|---|---|
| [`01_design.ipynb`](01_design.ipynb) | Pick a target strategy and hotspots, then generate candidate binders. **Path A** uses de novo generators (BoltzGen, BindCraft, AFDesign/ColabDesign, RSO, IgGM, mBER, Germinal). **Path B** redesigns a scaffold you supply (LigandMPNN/ProteinMPNN, AFDesign). Every run adds its candidates to a shared `candidates.csv`. |
| [`02_rank.ipynb`](02_rank.ipynb) | Re-score each candidate with models that played no part in designing it (Boltz-2, plus AF2Rank and Chai-1/Protenix as options), then choose your own metrics and cutoffs to filter and rank. |
| [`03_screen_submit.ipynb`](03_screen_submit.ipynb) | Developability checks on your top candidates: solubility with [Protein-Sol](https://protein-sol.manchester.ac.uk/sequence) and immunogenicity with [IEDB](https://www.iedb.org/). Then choose your final picks, write a rationale for each, and export the submission table. |

## Requirements

- A [Modal](https://modal.com/) account with GPU access.
- A Modal Volume whose name starts with `trem2-runs` and is unique to your team, e.g. `trem2-runs-teamA`. Attach the **same** Volume in all three notebooks. Step 0 of notebook 1 explains how.

The Modal-compatible design and scoring tools come from [biomodals](https://github.com/hgbrian/biomodals). The notebooks clone a patched fork, [ashley-gin/biomodals](https://github.com/ashley-gin/biomodals), which fixes several tools so they run end to end. Leave `GITHUB_USER` set to `ashley-gin`.

## Using these outside the course

Each notebook opens with a note about forking a "shared master copy". That applies to the class Modal workspace. If you're working on your own, open the notebooks in your own Modal workspace and skip the note.

## License

[MIT](LICENSE). The tools the notebooks call are under their own licenses; see each one's repository.
