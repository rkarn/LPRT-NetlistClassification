# Logic-Preserving Robustness Training for GNN-Based Netlist Classification

This repository contains the complete experimental pipeline for evaluating the robustness of multiple Graph Neural Network (GNN) architectures on logic-preserving perturbations of hardware netlists derived from ISCAS’85 and EPFL benchmark circuits.  
The work studies how different GNN architectures behave under resynthesis-based transformations and adversarial perturbation settings while analyzing embedding stability, prediction robustness, and representation invariance.

#### The ISCAS and EPFL netlist is downloaded from `https://github.com/jpsety/verilog_benchmark_circuits`.

---

# Repository Overview

This repository contains:

- Netlist resynthesis and perturbation generation pipeline
- Parsing and graph-construction pipeline
- Robustness-ready graph datasets
- Training/evaluation notebooks for multiple GNN architectures
- Held-out perturbation robustness evaluation
- Representation interpretability analysis
- Embedding drift and invariance visualization
- Final robustness metrics and generated plots

The repository evaluates the following architectures:

- GCN
- GraphSAGE
- GIN
- GAT
- MPNN
- APPNP
- GTN (Transformer-style GNN)
- HetGNN
- SGNN
- Graph U-Net (g-U-Net)

---

# Repository Structure

```text
.
├── robustness_graph_dataset/
├── robustness_ready_dataset/
├── cl_tasks_resynthesis/
├── verilog_benchmark_circuits/
│
├── Resyhtesis_for_dataset_generation.ipynb
├── parsing code for resynthesized netlists.ipynb
│
├── Robustness training GCN.ipynb
├── Robustness training GraphSAGE.ipynb
├── Robustness training GIN.ipynb
├── Robustness training GAT.ipynb
├── Robustness training MPNN.ipynb
├── Robustness training APPNP.ipynb
├── Robustness training GTN.ipynb
├── Robustness training HetGNN.ipynb
├── Robustness training SGNN.ipynb
├── Robustness training g-U-Net.ipynb
│
├── gcn_robustness_results/
├── gcn_robustness_results_v2/
├── gcn_robustness_all_heldout_results/
├── gcn_interpretability_plots/
│
├── graphsage_robustness_results_v2/
├── graphsage_robustness_all_heldout_results/
├── graphsage_interpretability_plots/
│
├── gin_robustness_results_v2/
├── gin_robustness_all_heldout_results/
├── gin_interpretability_plots/
│
├── gat_robustness_results_v2/
├── gat_robustness_all_heldout_results/
├── gat_interpretability_plots/
│
├── mpnn_robustness_results_v2/
├── mpnn_robustness_all_heldout_results/
├── mpnn_interpretability_plots/
│
├── appnp_robustness_results_v2/
├── appnp_robustness_all_heldout_results/
├── appnp_interpretability_plots/
│
├── gtn_robustness_results_v2/
├── gtn_robustness_all_heldout_results/
├── gtn_interpretability_plots/
│
├── hetgnn_robustness_results_v2/
├── hetgnn_robustness_all_heldout_results/
├── hetgnn_interpretability_plots/
│
├── sgnn_robustness_results_v2/
├── sgnn_robustness_all_heldout_results/
├── sgnn_interpretability_plots/
│
├── gunet_robustness_results_v2/
├── gunet_robustness_all_heldout_results/
├── gunet_interpretability_plots/
│
├── README.md
└── .gitattributes
```

---

# Notebook Descriptions

## `Resyhtesis_for_dataset_generation.ipynb`

Generates multiple logic-preserving resynthesized versions of the original ISCAS’85 and EPFL circuits using ABC-style synthesis transformations.

This notebook:
- Applies resynthesis transformations
- Generates perturbation families
- Produces transformed Verilog netlists
- Organizes perturbation tasks
- Creates robustness experiment splits

Generated perturbations include:
- Balance
- Rewrite
- Refactor
- Deep optimization
- LUT mapping
- Buffer insertion/removal
- DeMorgan rewrites
- Gate decomposition
- Fanout-preserving rewiring
- Inverter-pair insertion

---

## `parsing code for resynthesized netlists.ipynb`

Parses original and transformed Verilog netlists into graph representations suitable for PyTorch Geometric.

This notebook:
- Parses gate-level Verilog
- Constructs graph topology
- Extracts node-level structural features
- Builds edge indices
- Generates graph labels
- Produces PyG-ready graph objects

Generated outputs are stored under:
- `robustness_graph_dataset/`
- `robustness_ready_dataset/`

---

# Robustness Training Notebooks

Each notebook follows the same 4-stage experimental pipeline:

1. Controlled robustness training/evaluation
2. Held-out perturbation evaluation
3. Interpretability and embedding analysis
4. Combined robustness visualization figures

---

## `Robustness training GCN.ipynb`

Implements robustness evaluation using Graph Convolutional Networks (GCN).

Includes:
- Baseline clean-only training
- Resynthesis augmentation training
- Adversarial perturbation training
- Embedding drift analysis
- Cosine invariance analysis
- Decision-margin analysis

---

## `Robustness training GraphSAGE.ipynb`

Implements robustness evaluation using GraphSAGE.

Includes neighborhood aggregation robustness analysis under unseen perturbations.

---

## `Robustness training GIN.ipynb`

Implements robustness evaluation using Graph Isomorphism Networks (GIN).

Focuses on expressive message-passing robustness under logic-preserving transformations.

---

## `Robustness training GAT.ipynb`

Implements robustness evaluation using Graph Attention Networks (GAT).

Analyzes attention-based sensitivity to structural perturbations.

---

## `Robustness training MPNN.ipynb`

Implements robustness evaluation using Message Passing Neural Networks (MPNN).

Uses explicit learnable message/update functions for robustness experiments.

---

## `Robustness training APPNP.ipynb`

Implements robustness evaluation using APPNP propagation.

Studies personalized propagation robustness and representation invariance.

---

## `Robustness training GTN.ipynb`

Implements robustness evaluation using Transformer-style Graph Networks.

Uses TransformerConv-based graph transformer layers.

---

## `Robustness training HetGNN.ipynb`

Implements robustness evaluation using heterogeneous-style message passing.

Pseudo node types are inferred from node features to emulate heterogeneous aggregation behavior on homogeneous benchmark graphs.

---

## `Robustness training SGNN.ipynb`

Implements robustness evaluation using Signed Graph Neural Networks.

Pseudo signed edges are inferred deterministically from endpoint node-feature dominance.

---

## `Robustness training g-U-Net.ipynb`

Implements robustness evaluation using Graph U-Net architectures.

Studies hierarchical pooling robustness under structural perturbations.

## `Robustness training other MLs (non-GNNs).ipynb`

Implements the fully connected neural network (FCNN), decision tree (DT) and k-nearest neighbor (k-NN) instead of GNN to isnpect the performance of these non-GNN model for robustness training. 

---

# Dataset and Data Generation Folders

---

## `verilog_benchmark_circuits/`

Contains the original ISCAS’85 and EPFL benchmark Verilog netlists downloaded from:

`https://github.com/jpsety/verilog_benchmark_circuits`

---

## `cl_tasks_resynthesis/`

Contains generated resynthesized netlists and logic-preserving perturbation variants.

Includes:
- Transformation task outputs
- Intermediate synthesis artifacts
- Perturbation-family organization

---

## `robustness_graph_dataset/`

Contains parsed graph datasets generated from the transformed netlists.

Includes:
- Raw graph representations
- Structural metadata
- Intermediate graph construction artifacts

---

## `robustness_ready_dataset/`

Contains final PyTorch Geometric-ready datasets used for training and evaluation.

Includes:
- `graphs_pyg.pt`
- `graph_objects.pkl`
- Dataset manifests
- Feature configurations
- Train/validation/test split metadata

---

# Result Folders

Each architecture has three main output folders:

---

## `*_robustness_results_v2/`

Contains controlled robustness training results.

Includes:
- Training histories
- Best checkpoints
- Classification reports
- Confusion matrices
- Summary CSV files

---

## `*_robustness_all_heldout_results/`

Contains evaluation results on held-out logic-preserving perturbations.

Includes:
- Per-task robustness metrics
- Macro/weighted F1 scores
- Held-out perturbation evaluations
- Final pooled robustness summaries

---

## `*_interpretability_plots/`

Contains interpretability artifacts and embedding analysis outputs.

Includes:
- Embedding projection plots
- Embedding drift distributions
- Cosine invariance plots
- Decision-margin plots
- Raw-vs-learned drift plots
- Combined 8-subplot robustness figures
- Embedding CSV files
- Drift summary tables

---

# Experimental Settings

The repository evaluates robustness under three experimental regimes:

| Experiment | Description |
|---|---|
| `baseline_clean_only` | Training only on original clean circuits |
| `resynthesis_augmented` | Training on conventional resynthesis perturbations |
| `adversarial_seen_13_to_16` | Training including adversarial perturbation families |

Held-out perturbations include:

- Inverter-pair insertion
- Buffer insertion
- Buffer removal
- DeMorgan rewrites
- Gate decomposition
- Fanout-preserving rewiring

---

# Interpretability Analysis

The interpretability pipeline evaluates:

- Graph embedding drift
- Cosine similarity invariance
- Prediction confidence margins
- Structural drift vs learned drift
- Embedding-space clustering
- Perturbation family separability

Visualization methods include:

- PCA
- t-SNE
- Distribution boxplots
- Scatter plots
- Combined multi-panel robustness figures

---

# Dependencies

Main dependencies include:

```bash
- Python: torch, torch-geometric, numpy, pandas, scikit-learn, matplotlib
- Yosys and ABC for resynthesis
```

---

# Citation

If you use this repository or build upon this work, please cite the associated research paper.
