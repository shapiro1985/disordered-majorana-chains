[README.md](https://github.com/user-attachments/files/36723675/README.md)
# Interacting disordered Majorana chains

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21722322.svg)](https://doi.org/10.5281/zenodo.21722322)

How do disorder and interactions shape the phases of Majorana chains? These Python notebooks study the fully critical chain and the Majorana–Hubbard chain in symmetry classes BDI and D. They use parallel, self-consistent **inhomogeneous mean-field (MF)** calculations to map phase diagrams and **density-matrix renormalization group (DMRG)** calculations to benchmark entanglement entropy at selected points.

The notebooks also examine the finite-temperature charge-density-wave response, finite-size effects and the computational cost of the two methods.

The repository includes the numerical data for both MF and DMRG calculations. You can explore the saved results directly without rerunning the simulations.

## Explore the phase diagrams

1. On GitHub, select **Code → Download ZIP** and extract the archive, or clone the repository. Open a terminal in the repository root, keeping the directory structure intact.
2. Create a Python 3 environment and launch JupyterLab. These commands are for macOS or Linux.

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install jupyterlab numpy scipy matplotlib pandas sympy mpmath
   jupyter lab plotting_mean_field/phase_diagrams_plotting_scripts.ipynb
   ```

3. Run the setup cells, then the section for the model and symmetry class you want to explore.

The plotting notebook reads paths such as `../mean_field_data/raw/data_fully_critical_chain_BDI/`. If a file is missing, check that the kernel's working directory is `plotting_mean_field/` and that the data folder is alongside it. Some plotting cells use LaTeX. If LaTeX is unavailable, set `text.usetex` to `False` in those cells.

For the DMRG, runtime and finite-size notebooks, install the additional packages in the same environment. The Python import name for `physics-tenpy` is `tenpy`.

```bash
python -m pip install physics-tenpy joblib threadpoolctl
```

## Repository structure

All paths below are relative to the repository root.

| Folder | Contents |
| --- | --- |
| `mean_field_calculations/` | Five notebooks for the two chain models in BDI and D and the finite-temperature BDI charge-density-wave map. |
| `mean_field_data/raw/` | Saved NumPy arrays for phase diagrams and diagnostics. See `mean_field_data/raw_data_README.md` for file names and observables. |
| `plotting_mean_field/` | Three notebooks for phase diagrams, entanglement entropy, density and spectral diagnostics. |
| `dmrg_scripts_data_and_plotting/` | Eleven batch calculation notebooks and two plotting notebooks, with saved entropy data for both models. |
| `mf_vs_dmrg_runtime_CPU/` | One notebook comparing MF and DMRG for the same disorder realization, plus saved results. |
| `finite_size_scaling/` | One notebook for disorder averaging, entropy fits and finite-size plots, plus saved results. |

## Other starting points

- **Compare DMRG results across phases.** In `dmrg_scripts_data_and_plotting/`, open `plots_entropy_batches_fully_critical.ipynb` or `plots_entropy_batches_Majorana_Hubbard.ipynb`. The numbered notebooks generate the underlying batches.
- **Compare CPU times.** Open `mf_vs_dmrg_runtime_CPU/Majorana_BDI_DMRG_MF_CPU_benchmark.ipynb`. The benchmark reports solver time and entropy evaluation time separately.
- **Study finite-size effects.** Open `finite_size_scaling/Majorana_BDI_finite_size_scaling.ipynb`. The fitted entropy slopes describe finite systems and do not by themselves establish the thermodynamic limit.

For the last two notebooks, use the notebook's own directory as the working directory. Check `OUT` before running cells. To replot existing results, point it to the saved output folder and skip the simulation cells. Choose a separate output folder for new calculations.

### Benchmark conventions

| Parameter | MF vs. DMRG runtime | MF finite-size study |
| --- | --- | --- |
| Boundary conditions | Open | Periodic |
| Majorana modes | 400 | 100, 200, 300, 400 |
| −g/t | 0.15 | 0.25 |
| W/t | 0.4 | 0.4 |
| Disorder realizations | One shared realization | 100 per size |
| Segment sampling | Left-anchored, no position averaging (`Rq=1000`) | Nonwrapping positions, one complex site apart (`Rq=1`) |

In the runtime notebook, `L` counts complex-fermion sites and `N = 2*L` counts Majorana modes. In the finite-size notebook, `L_MAJORANA_VALUES` already counts Majorana modes. Multiply the stored segment lengths in `lengths` by two to express them in Majorana units.

## Citation

If you use the code or data, please cite the archived software.

Shapiro, Dmitriy S., Karcher, Jonas F., and Mirlin, Alexander D. (2026). *Mean-Field and DMRG Simulation Archive for Disordered Interacting Majorana Chains* (v2). Zenodo. [doi:10.5281/zenodo.21722322](https://doi.org/10.5281/zenodo.21722322)
