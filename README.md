# Data set: load sharing between a hemispherical asperity and a trapped fluid

Data, Abaqus input files and scripts for the article

> M. D. P. Lamura, M. I. Ammarullah, M. I. Maula, T. I. Winarni, A. P. Bayuseno, E. van der Heide, J. Jamari,
> "Load sharing between a hemispherical asperity and a trapped fluid in engineering and implant materials: closed-form solution and finite element analysis",
> submitted to European Journal of Mechanics - A/Solids.

## Download

The complete data set is provided as `TFM_dataset.zip` (51 MB) under **Releases**.

## Contents of the archive

| Folder | Content |
|---|---|
| `results/` | Results of 144 axisymmetric finite element analyses: final states, loading histories, contact pressure distributions and stress fields |
| `inputs/` | Abaqus input templates and `make_inputs.py`, which regenerates the input file of every analysis |
| `postprocessing/` | Abaqus Python scripts for the export of the results |
| `analysis/` | `reproduce.py`, which recomputes all numbers, tables and figures of the article |
| `data_dictionary.csv` | Meaning and unit of every column |
| `README.md` | Full description, conventions and instructions |

Units: N, mm, MPa. The contact pressure is given in excess of the cavity pressure.

## Reproducing the article

```
cd TFM_dataset/analysis
python reproduce.py output
```

Python 3 with numpy, pandas and matplotlib is required.
