# Port of pyEQL Pourbaix changes (PR KingsburyLab/pyEQL#369) to pymatgen

Branch `claude/project-thread-6jp63o`, based on materialsproject/pymatgen `main` @ 349ab92 (2026-12-06).
Source: pyEQL PR #369 head `9d31534` (`src/pyEQL/pourbaix/`). Scratch notes for local review; delete before any upstream PR.

## Ported

### `analysis/compatibility/__init__.py` — `MaterialsProjectAqueousCompatibility`
All new behavior is opt-in; defaults reproduce upstream exactly (existing tests unchanged).

| kwarg | default (upstream) | pyEQL PR value |
|---|---|---|
| `entropy_reference` | `"kubaschewski"` (298 K) | `"nbs"` (300 K; O2 0.311731, N2 0.300729, F2 0.315562, Cl2 0.339373, H2O 0.076963 eV/atom) |
| `solid_entropies` | `False` | `True` (UMA uma-s-1p1 phonon -TS at 300 K for 963 solids, NIST-NBS fallback; `data/phonon_entropies.json`) |
| `hydrate_correction` | `True` | `False` |
| `nitrogen_correction` (eV/N) | `0.0` | `0.26` |
| `universal_solid_shift_eV_per_atom` | `0.0` | `-0.055` (tutorials: `-0.062`) |

New constants: `MU_CO2 = -4.0004` eV (NBS CO2(aq)), `MU_C = MU_CO2 - 2*MU_H2O`.

To reproduce the PR's compatibility scheme:

```python
from pymatgen.analysis.compatibility import MaterialsProjectAqueousCompatibility
compat = MaterialsProjectAqueousCompatibility(
    solid_compat=None,  # tutorials used r2SCAN entries with no solid compat
    entropy_reference="nbs",
    solid_entropies=True,
    hydrate_correction=False,
    nitrogen_correction=0.26,
    universal_solid_shift_eV_per_atom=-0.062,
)
```

Kept from upstream rather than the PR copy: adjustment `cls` recorded as module/class only, and
`verbose`/`on_error` forwarded to `solid_compat`.

### `analysis/pourbaix_diagram.py` — open-CO2 Pourbaix diagrams
- `PourbaixEntry`: `nCO2`, `nH2O_CO2`, `npH_CO2`, `nPhi_CO2`, `energy_CO2`, `normalization_factor_CO2`,
  `n_conc`, `energy_without_conc_term`, `reduced_formula_normalization`, plus new methods
  `energy_at_conditions_CO2(pH, V, mu_CO2)` and `normalized_energy_at_conditions_CO2(...)`.
  `MultiEntry` aggregates the new quantities.
- `PourbaixDiagram(open_CO2=False, mu_CO2=None)`, `process_multientry_CO2`, `get_CO2_pourbaix_domains`.

Fixes relative to the PR (the PR's known gaps, plus one new one found while porting):
- **Hull pre-filter (new bug in PR):** `_convert_entries_to_points` used closed-system npH/nPhi/energy in
  open-CO2 mode, so `_preprocess_pourbaix_entries` dropped valid carbonate combinations. For C-Na-Sn at air
  CO2 the PR finds 13 stable domains vs 16 from brute-force enumeration (missing e.g. Na2CO3(s) + SnO2(s)).
  Now uses open-CO2 coordinates and matches brute force (tested).
- `find_stable_entry`, `get_stable_entry`, `get_hull_energy`, `get_decomposition_energy` (and so
  `PourbaixPlotter.plot_entry_stability`) now use open-CO2 energies when `open_CO2=True`.
- `as_dict`/`from_dict` keep `open_CO2` and `mu_CO2`.
- No monkeypatching of `self.process_multientry`; `process_multientry(_CO2)` and
  `get_(CO2_)pourbaix_domains` share private helpers instead of near-copies.
- The PR's commented-out `test_calcite` and `test_multi_element` now pass; calcite boundary checked
  against the analytic pH (8.128 for 1 mM Ca, air CO2).

## Not ported, and why
- **`comp_dict` as a list** (base `pourbaix` branch): duplicates MultiEntries / drops all but the last
  sub-composition with `nproc`, breaks `get_decomposition_energy`, and predates upstream's H/O stripping.
- **PHREEQC speciation** (`generate_solution_objects`, `ion_pourbaix_entries`): needs pyEQL, which depends on
  pymatgen. Belongs in pyEQL.
- **NBS tables / `modified_get_ion_reference_data_for_chemsys` / default reference solids**: the ion
  reference data path lives in mp-api/MPContribs, not pymatgen. mp-api's `get_pourbaix_entries` already
  supports user entries, r2SCAN and `solid_compat=None`.
- **Revised `mpr_reference_ion_database.json`**: same reason (mp-api data). Note it contains a likely error:
  S2O4[2-] and H2S2O4(aq) are exactly half the NBS values (-300.15 vs -600.3; -308.4 vs -616.6 kJ/mol).
- **`npH` setter** (dead code) and **`energy_without_phi_term(_CO2)`** (declared as properties that take an
  argument, so `V` could never be passed; superseded by `energy_at_conditions_CO2`).
- **`PourbaixEntry.correction = 0.0`**: unused.
- **`get_CO2_pourbaix_domains` default V limit of [-4, 2]**: upstream's default is now [-4, 4], so I used that.

## Known remaining limitations of open-CO2 mode
- `filter_solids` still filters on the closed-C phase diagram (same as the PR).
- C/H/O-only ions (CO3[2-], HCO3-) are treated as part of the reservoir and excluded from the diagram.
- Multi-element ions in closed mode still keep their own concentration (default 1e-6), as upstream.
