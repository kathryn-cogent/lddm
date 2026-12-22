# Comprehensive Guide to LDDM Programmable Design

This guide explains how to configure and run the LDDM programmable (iterative) design process, covering search parameters, filters, size control, and interaction constraints.

---

### 1. Search & Budget Parameters (`itergen_params`)

These parameters control the "depth" and "width" of the chemical space exploration.

*   **`n_samples_per_iter`**: The number of molecules sampled in each iteration.
    *   *Recommendation*: If your filters are strict (e.g., many molecules fail), increase this to `128`, `256`, or `512` to ensure enough candidates pass to the next stage.
*   **`max_sampling_iter`**: The maximum number of expansion cycles (iterations).
    *   *Recommendation*: Set to `10`–`20` for complex tasks (like bridging two distant fragments) to allow the model enough "steps" to find a valid solution.
*   **`stop_after_n_mols`**: (Optional) Stops the entire process once a certain number of valid molecules are found, even if `max_sampling_iter` hasn't been reached.

---

### 2. Global Filtering (Chemical Sanity)

The **Global Filter** ensures the ligand is a valid chemical entity in isolation before it is evaluated against the protein pocket.

*   **`filtering_criterion_global`**: Typically set to `basic_filter`.
*   **`basic_filter`**: Performs two main checks:
    *   **`medchem.valid`**: Uses RDKit to ensure the molecule has valid valences and can be successfully sanitized.
    *   **`medchem.connected`**: Ensures the molecule is a single connected piece.
        *   *Note*: If you start with disconnected fragments (e.g., `FRAG1.FRAG2`), the model **must** successfully build a chemical bridge between them to pass this filter.

---

### 3. Local Filtering (Pocket-Specific)

These filters evaluate how the ligand fits into the protein environment. They are listed under the `local_filtering_evaluators` section.

*   **`clashes_local`**: Rejects molecules that have steric overlaps with protein atoms.
*   **`posebusters_local`**: Uses the PoseBusters suite to check for physical realism, including bond strain and proper intermolecular distances.
*   **`validity3d_local`**: A data-driven check that compares bond lengths, angles, and torsions against a reference dataset of high-quality ligands.
    *   **Requirement**: You must provide a path to reference ligands via `reference_mols_validity3d: path/to/mols.sdf` in your config.
*   **`interactions_local`**: Mandates that the ligand forms specific desired contacts with protein residues (option to provide a constraints file).

---

### 4. Interaction Constraints System

To force the model to maintain specific "key" interactions, you use a combination of the YAML configuration and a JSON constraints file.

#### `interactions` (YAML List)
Defines the "Universe" of interaction types the model tracks (e.g., `[HBDonor, HBAcceptor, Hydrophobic, UHB]`).
*   **`UHB` (Unsatisfied Hydrogen Bond)**: A penalty metric. If a polar group on your ligand is not making a bond with the protein, it is flagged as unsatisfied and the fragment may be discarded.

#### `frag_filtering_constraints_path` (JSON File)
A mapping of specific protein residues to required interaction types.
**Example `constraints.json`**:
```json
{
  "TYR35.A": ["Hydrophobic", "PiStacking"],
  "ASP12.A": ["HBAcceptor"],
  "HIS95.A": "*"
}
```
*Note: `"*"` is a wildcard meaning any supported interaction with that residue is valid.*

---

### 5. Size and Sampling Control (`sampling_params`)

These parameters define the target size of the generated ligands.

*   **`molecule_size`**: Sets the target atom count.
    *   `25`: Exactly 25 atoms (including the starting fragment).
    *   `"uniform_20_30"`: Randomly selects a size between 20 and 30 atoms for each sample.
    *   `"ground_truth"`: Matches the size of the ligand provided in the `ligand` path of your YAML.
*   **`sample_with_ground_truth_size`**: A boolean flag. If `true`, it overrides `molecule_size` to match the atom count of your input reference ligand.

---

### 6. Example Configuration Snippet

```yaml
checkpoint: checkpoints/lddm.ckpt
protein: <path-to-protein.pdb>
ligand: <path-to-ligand.sdf>
starting_fragments: <path-to-fragments.sdf>  # Option to provide starting fragments
output: <output-path-prefix>  # e.g. /my/path/prefix_
verbose: true  # Can set to false if you don't want additional logging
seed: 42
sampling_params:
  batch_size: 16
  n_steps: 100
  molecule_size: uniform_42_50
itergen_params:
  n_samples_per_iter: 64
  max_sampling_iter: 15
  filtering_criterion_global: basic_filter
  adaptive_thresholds_global: {}
  fragment_filtering_criterion: basic_filter
  local_filtering_evaluators: [posebusters_local, validity3d_local, clashes_local, interactions_local]  # Can get rid of the options here that you don't want. Interactions local must be used if providing a constraints file
  frag_filtering_constraints_path: <path-to-constraints.json>
  reference_mols_validity3d: data/validity3d/ligands.sdf  # Needed if using validity3d_local filter above
  pb_conf: mol_fast
  pb_conf_local: mol_fast
  filter_results: true
  filtering_criterion_final: filter_results
  interactions: [UHB, HBAcceptor, HBDonor]  # Can modify these
  reduce: reduce
```

---

### 7. Running the Generation

Execute the script from the project root.

```bash
# Run the script and output logs to a log file
python -u scripts/generate_programmable_design.py 2>&1 | tee -a <output-logs-filepath.log> 
```

---

### 8. Troubleshooting

*   **"No molecules passed selection"**: 
    1. Check logs (run with `--verbose`).
    2. Increase `n_samples_per_iter`.
    3. Relax strict filters like `posebusters_local` or `clashes_local` to see if the model can find any solution at all.
*   **"medchem.connected: False"**: Means the model is generating disconnected molecules
