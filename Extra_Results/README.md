# Extra LPRT Robustness Experiments

This repository contains the additional notebooks used to extend the Logic-Preserving Robustness Training (LPRT) experiments for GNN-based gate-level netlist classification. The notebooks include resynthesis generation, resynthesized-netlist parsing, structural statistics, two enhanced held-out testing protocols, representative metric extraction, and non-GNN baseline experiments.

The repository is intended to accompany the revised paper and supplementary material. The enhanced-testing results are reported in the supplementary document. The enhanced-testing2 notebooks use a different held-out test set from enhanced testing and are used to study how the choice of held-out resynthesis families affects GNN robustness.

---

## 1. Repository Contents

The repository contains the following notebooks.

```text
parsing code for resynthesized netlists.ipynb
Resynthesis_for_dataset_generation.ipynb
Resynthesis_detailed_statistics.ipynb

Robustness training APPNP enhanced testing.ipynb
Robustness training APPNP enhanced testing2.ipynb

Robustness training GAT enhanced testing.ipynb
Robustness training GAT enhanced testing2.ipynb

Robustness training GCN enhanced testing.ipynb
Robustness training GCN enhanced testing2.ipynb
Robustness training GCN.ipynb

Robustness training GIN enhanced testing.ipynb
Robustness training GIN enhanced testing2.ipynb

Robustness training GraphSAGE enhanced testing.ipynb
Robustness training GraphSAGE enhanced testing2.ipynb

Robustness training GTN enhanced training.ipynb
Robustness training GTN enhanced training2.ipynb

Robustness training g-U-Net enhanced testing.ipynb
Robustness training g-U-Net enhanced testing2.ipynb

Robustness training HetGNN enhanced testing.ipynb
Robustness training HetGNN enhanced testing2.ipynb

Robustness training MPNN enhanced testing.ipynb
Robustness training MPNN enhanced testing2.ipynb

Robustness training other MLs (non-GNNs).ipynb

Robustness training SGNN enhanced testing.ipynb
Robustness training SGNN enhanced testing2.ipynb

Robustness_representative_missing_values.ipynb
```

---

## 2. Purpose of This Repository

The notebooks support the additional LPRT experiments used for the revised paper. The repository has four main purposes:

1. Generate logic-preserving resynthesized netlists.
2. Parse resynthesized netlists into graph datasets.
3. Train and evaluate multiple GNNs under enhanced held-out resynthesis protocols.
4. Extract structural statistics and representative metrics for paper figures and tables.

The experiments evaluate whether GNN classifiers remain accurate when the same source circuit is transformed into structurally different but functionally equivalent gate-level netlists.

---

## 3. Required Ready Dataset

The GNN notebooks assume that the parsed PyTorch Geometric datasets already exist in the following structure:

```text
robustness_ready_dataset/
  iscas85/
    graphs_pyg.pt
    dataset_manifest.csv
    task_vocab.csv

  epfl/
    graphs_pyg.pt
    dataset_manifest.csv
    task_vocab.csv
```

The parsing notebook creates these files from the generated resynthesized netlists.

---

## 4. Resynthesis and Parsing Notebooks

### 4.1 `Resynthesis_for_dataset_generation.ipynb`

This notebook generates the resynthesized netlist variants used by the LPRT pipeline.

The generated variants include:

- original netlists,
- ABC/Yosys resynthesis and remapping,
- LUT4 and LUT6 technology mapping,
- LUT4 and LUT6 decomposition variants,
- gate decomposition variants,
- wrapper variants such as buffer wrappers and inverter-pair wrappers.

The notebook produces the transformed Verilog/netlist files that are later parsed into graph objects.

---

### 4.2 `parsing code for resynthesized netlists.ipynb`

This notebook parses the generated resynthesized netlists into graph objects used by the GNN training notebooks.

It creates or updates:

```text
robustness_ready_dataset/{split}/graphs_pyg.pt
robustness_ready_dataset/{split}/dataset_manifest.csv
robustness_ready_dataset/{split}/task_vocab.csv
```

where `{split}` is either:

```text
iscas85
epfl
```

---

### 4.3 `Resynthesis_detailed_statistics.ipynb`

This notebook computes graph-space structural statistics for each resynthesis type.

The statistics include:

- number of graphs,
- number of circuits,
- mean node count,
- mean edge count,
- mean cell count,
- percentage change relative to the training-pool baseline.

These statistics support the refined structural-statistics table in the revised paper.

---

## 5. Enhanced Testing Protocol

The notebooks named:

```text
Robustness training <MODEL> enhanced testing.ipynb
```

evaluate the first enhanced held-out split.

This protocol was used for the enhanced-testing results captured in the supplementary document.

### 5.1 Enhanced-Testing Training Tasks

```text
01_original
02_balance
06_gs_and_or_not
07_gs_and_or_xor_not
08_gs_nand_not
09_lib_area
10_lib_delay
11_lut4
12_lut6_abc9
13_lut6_train_a
14_lut6_train_b
17_lut4_train_a
18_lut4_train_b
21_gate_decomp_train_a
22_gate_decomp_train_b
```

### 5.2 Enhanced-Testing Validation Tasks

```text
03_rewrite
15_lut6_val
19_lut4_val
23_gate_decomp_val
```

### 5.3 Enhanced-Testing Held-Out Test Tasks

```text
04_refactor
05_deep
16_lut6_test
20_lut4_test
24_gate_decomp_test
```

The held-out test set is never used for checkpoint selection.

The model checkpoint is selected using validation macro F1 only. After selection, the model may be refit on the enhanced train+validation set for the selected number of epochs and then evaluated once on the held-out test set.

---

## 6. Enhanced Testing2 Protocol

The notebooks named:

```text
Robustness training <MODEL> enhanced testing2.ipynb
```

or, for GTN:

```text
Robustness training GTN enhanced training2.ipynb
```

evaluate a second enhanced held-out split.

Enhanced testing2 uses a different held-out test set than enhanced testing. Its purpose is to examine whether the selected held-out resynthesis family strongly affects the measured robustness of each GNN.

### 6.1 Enhanced-Testing2 Requested Validation Tasks

```text
03_rewrite
04_refactor
05_deep
07_gs_and_or_xor_not
```

### 6.2 Enhanced-Testing2 Held-Out Test Tasks

```text
02_balance
06_gs_and_or_not
08_gs_nand_not
09_lib_area
10_lib_delay
```

### 6.3 Enhanced-Testing2 Training Tasks

All remaining usable task views are assigned to training, subject to strict hash-priority filtering.

### 6.4 Validation Fallback

In some enhanced-testing2 runs, strict hash-priority filtering may remove all requested validation graphs or make validation class coverage unusable. In that case, the notebook may add safe fallback validation tasks:

```text
15_lut6_val
19_lut4_val
23_gate_decomp_val
```

The notebook prints whether fallback validation was used and records the active task assignment in the output files.

---

## 7. GNN Models Included

The repository includes enhanced-testing and enhanced-testing2 notebooks for the following GNN architectures.

| Model | Enhanced-testing notebook | Enhanced-testing2 notebook |
|---|---|---|
| GCN | `Robustness training GCN enhanced testing.ipynb` | `Robustness training GCN enhanced testing2.ipynb` |
| GraphSAGE | `Robustness training GraphSAGE enhanced testing.ipynb` | `Robustness training GraphSAGE enhanced testing2.ipynb` |
| GIN | `Robustness training GIN enhanced testing.ipynb` | `Robustness training GIN enhanced testing2.ipynb` |
| GAT | `Robustness training GAT enhanced testing.ipynb` | `Robustness training GAT enhanced testing2.ipynb` |
| MPNN | `Robustness training MPNN enhanced testing.ipynb` | `Robustness training MPNN enhanced testing2.ipynb` |
| APPNP | `Robustness training APPNP enhanced testing.ipynb` | `Robustness training APPNP enhanced testing2.ipynb` |
| G-U-Net | `Robustness training g-U-Net enhanced testing.ipynb` | `Robustness training g-U-Net enhanced testing2.ipynb` |
| SGNN | `Robustness training SGNN enhanced testing.ipynb` | `Robustness training SGNN enhanced testing2.ipynb` |
| HetGNN | `Robustness training HetGNN enhanced testing.ipynb` | `Robustness training HetGNN enhanced testing2.ipynb` |
| GTN | `Robustness training GTN enhanced training.ipynb` | `Robustness training GTN enhanced training2.ipynb` |

The repository also includes:

```text
Robustness training other MLs (non-GNNs).ipynb
```

for non-GNN baseline experiments.

---

## 8. Common Experimental Policy

All enhanced GNN notebooks follow the same experimental policy.

### 8.1 Checkpoint Selection

The checkpoint is selected using:

```text
validation macro F1
```

The held-out test set is never used for checkpoint selection.

### 8.2 Optional Refit

After selecting the best validation epoch, the model may be refit on:

```text
train + validation
```

for the selected number of epochs, bounded by notebook-specific minimum and maximum refit settings.

The held-out test set remains fully held out and is evaluated only after checkpoint selection and optional refit.

### 8.3 Strict Hash-Priority Filtering

The notebooks apply strict hash-priority filtering to reduce leakage across train, validation, and held-out test splits.

The priority order is:

```text
held-out test > validation > training
```

Filtering rules:

- held-out test graphs are kept,
- validation graphs that duplicate held-out test graphs are removed,
- training graphs that duplicate validation or held-out test graphs are removed.

The filtering uses exact and type-edge hash keys when available.

A filter audit is saved in each model-specific output directory.

---

## 9. Typical Notebook Cell Structure

Most model notebooks follow a three-cell structure.

### 9.1 Cell 1: Training and Held-Out Evaluation

Cell 1 usually performs:

1. loading the ready graph dataset,
2. assigning the enhanced split,
3. applying strict hash-priority filtering,
4. training over multiple seeds,
5. selecting checkpoints by validation macro F1,
6. optionally refitting on train+validation,
7. evaluating held-out test graphs,
8. saving summaries, predictions, confusion matrices, and model checkpoints.

Typical outputs include:

```text
<Model>_enhanced_resynthesis_holdout_summary.csv
<Model>_enhanced_resynthesis_holdout_multiseed_aggregate.csv
<Model>_enhanced_resynthesis_holdout_validation_per_task.csv
<Model>_enhanced_resynthesis_holdout_test_per_task.csv
<Model>_enhanced_resynthesis_holdout_strict_hash_filter_audit.csv
```

For enhanced testing2, the filenames may include `testing2` instead of `enhanced_resynthesis_holdout`.

---

### 9.2 Cell 2: Summary Tables

Cell 2 usually reads Cell 1 outputs and creates:

- seed-level compact summaries,
- multi-seed aggregate summaries,
- validation-task summaries,
- held-out-test-task summaries,
- strict-hash-filter summaries,
- paper-ready CSV and LaTeX tables.

---

### 9.3 Cell 3: Diagnostics and Plots

Cell 3 usually creates:

- prediction-level diagnostics,
- per-task summaries,
- per-class summaries,
- confidence and margin summaries,
- misclassification summaries,
- averaged confusion matrices,
- training curves,
- validation curves,
- paper-ready figures.

---

## 10. Memory-Safe Variants

Some models required memory-safe revisions because the original implementations triggered allocation errors on large graphs or during refit.

### 10.1 Memory-Safe MPNN

The memory-safe MPNN avoids materializing large edge-wise message tensors. It transforms node states once and aggregates messages in chunks.

### 10.2 Memory-Safe G-U-Net

The memory-safe G-U-Net avoids PyG `GraphUNet.augment_adj()`, which can expand adjacency matrices. The replacement uses:

```text
GCNConv
TopKPooling
bottleneck GCNConv
explicit unpooling
GCNConv
```

without adjacency squaring.

### 10.3 Memory-Safe GTN

The memory-safe GTN avoids PyG `TransformerConv`, which can materialize large tensors of shape similar to:

```text
[num_edges, heads, hidden_dim]
```

The replacement uses chunked sparse Q/K/V attention and splits the hidden dimension across heads.

These memory-safe variants preserve the same split policy, checkpoint policy, metrics, and reporting format used by the other models.

---

## 11. Representative Metrics

The notebook:

```text
Robustness_representative_missing_values.ipynb
```

is used to collect and consolidate representative metrics for the revised paper figures.

The metrics include:

```text
D_emb      : embedding drift
S_cos      : cosine similarity to the original embedding
margin     : prediction margin
raw_drift  : raw structural drift
accuracy   : held-out accuracy
```

The final extended-metric plots use retained held-out tasks from enhanced testing:

```text
16_lut6_test
20_lut4_test
24_gate_decomp_test
```

The paper-facing names are:

```text
LUT6 dec. + inv.-pair/buf wr.
LUT4 dec. + buf/inv.-pair wr.
Gate dec. + five-buf wr.
```

Missing representation-level values are represented as:

```text
NaN
```

A `NaN` means the corresponding value was not saved or was not recoverable for that architecture and metric pair. It should not be interpreted as zero drift, zero similarity, or zero margin.

---

## 12. Output Directory Naming

Each notebook defines its own output directory using variables such as:

```python
RESULTS_ROOT
OUT_DIR
TABLE_OUT_DIR
PLOTS_DIR
```

The exact directory name should be checked inside the notebook. Typical examples include:

```text
gcn_lprt_enhanced_testing_results_v1/
gcn_lprt_enhanced_testing2_results_v1/

graphsage_lprt_enhanced_testing_results_v1/
graphsage_lprt_enhanced_testing2_results_v1/

gin_lprt_enhanced_testing_results_v1/
gin_lprt_enhanced_testing2_results_v1/

gat_lprt_enhanced_testing_results_v1/
gat_lprt_enhanced_testing2_results_v1/

mpnn_lprt_enhanced_testing_results_v1/
mpnn_lprt_enhanced_testing2_results_v1/

appnp_lprt_enhanced_testing_results_v1/
appnp_lprt_enhanced_testing2_results_v1/

gunet_lprt_enhanced_testing_results_v2_memorysafe/
gunet_lprt_enhanced_testing2_results_v1/

hetgnn_lprt_enhanced_testing_results_v1/
hetgnn_lprt_enhanced_testing2_results_v1/

sgnn_lprt_enhanced_testing_results_v1/
sgnn_lprt_enhanced_testing2_results_v1/

gtn_lprt_enhanced_testing_results_v2_memorysafe/
gtn_lprt_enhanced_testing2_results_v1/
```

The authoritative output path is the `RESULTS_ROOT` value inside each notebook.

---

## 13. Suggested Reproduction Order

If the ready graph dataset already exists, start at Step 4.

### Step 1: Generate resynthesized netlists

Run:

```text
Resynthesis_for_dataset_generation.ipynb
```

### Step 2: Parse resynthesized netlists

Run:

```text
parsing code for resynthesized netlists.ipynb
```

This creates the ready graph dataset under:

```text
robustness_ready_dataset/
```

### Step 3: Compute resynthesis statistics

Run:

```text
Resynthesis_detailed_statistics.ipynb
```

This creates the structural-statistics outputs used in the refined paper table.

### Step 4: Run enhanced-testing notebooks

Run the notebooks ending in:

```text
enhanced testing.ipynb
```

or, for GTN:

```text
Robustness training GTN enhanced training.ipynb
```

These reproduce the first enhanced held-out protocol.

### Step 5: Run enhanced-testing2 notebooks

Run the notebooks ending in:

```text
enhanced testing2.ipynb
```

or, for GTN:

```text
Robustness training GTN enhanced training2.ipynb
```

These reproduce the second held-out protocol with a different held-out resynthesis set.

### Step 6: Generate representative metric values and plots

Run:

```text
Robustness_representative_missing_values.ipynb
```

This consolidates the retained-task representative metrics and supports the extended-metric plots used in the revised paper.

---

## 14. Enhanced Testing Versus Enhanced Testing2

Enhanced testing and enhanced testing2 should not be treated as identical experiments.

### Enhanced testing

Enhanced testing uses the held-out test set:

```text
04_refactor
05_deep
16_lut6_test
20_lut4_test
24_gate_decomp_test
```

These results are captured in the supplementary document. The refined paper table focuses on the retained decomposition-style held-out tasks:

```text
16_lut6_test
20_lut4_test
24_gate_decomp_test
```

### Enhanced testing2

Enhanced testing2 uses the held-out test set:

```text
02_balance
06_gs_and_or_not
08_gs_nand_not
09_lib_area
10_lib_delay
```

This protocol is used to study how the choice of held-out resynthesis type changes the measured robustness of the GNNs.

---

## 15. Notes for Users

1. The held-out test set is never used for checkpoint selection.
2. Validation macro F1 is the checkpoint-selection metric.
3. Strict hash-priority filtering is applied before training and evaluation.
4. Some enhanced-testing2 notebooks may activate fallback validation tasks.
5. Memory-safe variants were introduced only to avoid memory allocation failures.
6. Enhanced testing and enhanced testing2 use different held-out test sets.
7. `NaN` values in representative metric outputs indicate missing saved metrics, not numerical zero.
8. The exact output folder for each run is controlled by the `RESULTS_ROOT` variable inside the corresponding notebook.

---

## 16. Paper and Supplement Mapping

The supplementary document reports the enhanced-testing results.

The revised paper uses the retained decomposition-style enhanced-testing tasks:

```text
16_lut6_test
20_lut4_test
24_gate_decomp_test
```

with the paper-facing names:

```text
LUT6 dec. + inv.-pair/buf wr.
LUT4 dec. + buf/inv.-pair wr.
Gate dec. + five-buf wr.
```

Enhanced testing2 is a complementary stress-test protocol showing that robustness depends strongly on which resynthesis families are held out.

---

## 17. Release Note

This repository is organized for transparent reproduction of the additional LPRT robustness experiments. It provides the notebooks needed to audit the resynthesis protocol, graph parsing, split assignment, strict hash-priority filtering, model training, held-out evaluation, representative metric extraction, and paper-ready plotting.