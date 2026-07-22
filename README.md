# Logic-Preserving Robustness Training for GNN-Based Netlist Classification

This repository contains the complete experimental pipeline for evaluating the robustness of multiple Graph Neural Network (GNN) architectures on logic-preserving perturbations of hardware netlists derived from ISCAS’85 and EPFL benchmark circuits.  
The work studies how different GNN architectures behave under resynthesis-based transformations or logic preserving perturbation settings while analyzing embedding stability, prediction robustness, and representation invariance.

## [Supplementary document](Supplementary_Document.pdf) provide additional results and artificats that were omitted in the main paper due to space constraints. The source for those results are available in [Extra_Results](Extra_Results) folder 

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

## `Robustness training GCN.ipynb`

Implements robustness evaluation using Graph Convolutional Networks (GCN).

Includes:
- Resynthesis augmentation training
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

Implements the fully connected neural network (FCNN), decision tree (DT) and k-nearest neighbor (k-NN) instead of GNN to inspect the performance of these non-GNN model for robustness training. 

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

Each architecture has two main output folders:

---

## `*_lprt_all_helpout_results/`

Contains controlled robustness training results.

Includes:
- Training histories
- Best checkpoints
- Classification reports
- Confusion matrices
- Summary CSV files

---

## `*_lprt_interpretability_plots/`

Contains interpretability artifacts and embedding analysis outputs.

Includes:
- Embedding drift distributions
- Cosine invariance 
- Decision-margin 
- Raw-vs-learned drift 
- Embedding CSV files
- Drift summary tables

---
## `representative_metric_plots`

Contains the plots and respective python code to generate those plots. These are generated after extrating the values for each of the representative metrics from the `Representative_metric_values.txt`. 


#### A consolidated latex table containing all the interpretability results are available in `Representative_metric_values.txt`.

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
