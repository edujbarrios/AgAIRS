# Profile: scientific-ml

**Purpose.** Machine learning for scientific data and physical systems: surrogates, physics-informed networks, operator learning, scientific arrays.

**Activate when** data carry physical units or the model must respect equations, conservation laws or domain constraints.

| | Skills |
|---|---|
| Core | `scientific-machine-learning`, `physics-informed-networks`, `mathematical-reasoning`, `dataset-discovery`, `model-evaluation` |
| Optional | `custom-loss-functions`, `training-stability-debugging`, `graph-neural-networks`, `time-series-research`, `statistical-analysis`, `neural-architecture-design` |

**Protocols.** [architecture-design-and-search](../protocols/architecture-design-and-search.md), [model-training](../protocols/model-training.md).

**External tools (optional).** xarray, h5py, NetCDF/FITS readers, PyTorch or JAX.

**Expected artifacts.** Problem formulation with units; residual and boundary-loss definitions; validation against analytical or numerical reference solutions.

**Hardware.** Loss balancing and higher-order derivatives can be memory-intensive.

**Datasets.** Spatial and temporal blocking for splits; units and coordinate systems recorded.

**Reproducibility.** Solver settings, collocation sampling, loss weights.

**Metrics.** Error against reference solutions (relative L2, max error), conservation violations, extrapolation error.

**Security.** Respect data licences of scientific repositories.

**Completion.** Model compared against a numerical or classical baseline, with extrapolation limits stated.
