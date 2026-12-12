# ELL409 Tree-Type Neural Network

This project revisits a differentiable tree-type neural network in which every internal node and every leaf is a small neural network. It was completed for ELL409 as an experiment on **Cats vs Dogs** and **CIFAR-10**.

- A shared CNN produces one feature vector for each image.
- Every internal node is an MLP that predicts a soft probability of taking the right branch.
- Every leaf is an MLP that produces a class distribution.
- The final prediction is the weighted sum of all leaf distributions, with each weight equal to the product of the routing probabilities along that leaf's path.
- A depth-\(d\) tree contains \(2^d-1\) routing MLPs and \(2^d\) leaf MLPs.

The full report is available in [Tree_type_network_revisited_ELL409_report.pdf](./Tree_type_network_revisited_ELL409_report.pdf). It includes the architecture, recorded experiments, plots, receptive-field discussion, and conclusions.

## Project Goals

The assignment investigated:

1. A neural tree architecture on Cats vs Dogs.
2. A neural tree architecture on CIFAR-10.
3. Learned feature extraction with a shared CNN.
4. Intentional overfitting on a small memorization subset.
5. Capacity and double-descent experiments.
6. Node routing and receptive-field visualization.
7. Attempted model-size reduction.

## Repository Contents

| File | Purpose |
| --- | --- |
| [cifar10_soft_neural_tree_colab.ipynb](./cifar10_soft_neural_tree_colab.ipynb) | CIFAR-10 baseline, smoke test, capacity sweep, overfitting, checkpointing, predictions, and visualization |
| [cats_vs_dogs_soft_neural_tree_colab.ipynb](./cats_vs_dogs_soft_neural_tree_colab.ipynb) | Cats vs Dogs training and five-model size sweep |
| [Tree_type_network_revisited_ELL409_report.pdf](./Tree_type_network_revisited_ELL409_report.pdf) | Final ELL409 report |
| [draft results.md](./draft%20results.md) | Collected experimental logs and result tables |
| `cifar10-checkpoints/` | Saved CIFAR-10 model checkpoints |

The CIFAR-10 notebook's baseline profile is enabled by default. The capacity sweep, minimization sweep, and other optional experiments are explicitly controlled with notebook flags.

## Architecture

### Shared Feature Extractor

The baseline CIFAR-10 feature extractor consists of three convolutional blocks followed by adaptive average pooling and a linear projection. The Cats vs Dogs feature extractor uses a three-block CNN with max pooling and an adaptive pooled feature vector.

The CIFAR-10 memorization experiment replaces the baseline feature extractor with a spatially preserving version that flattens a `64 x 8 x 8` feature map before projection. This raises the depth-2 model size to **641,323 parameters**.

### Soft Routing

At every internal node:

\[
r_j(f)=\sigma(W_jf+b_j)
\]

The result is the probability of taking the right branch. Routing is differentiable and soft, so every route and every leaf is evaluated during training.

At a depth-\(d\) tree:

- The root and all internal nodes receive the same learned feature vector.
- A leaf weight is the product of left and right routing probabilities along its path.
- The final probability vector is the weighted sum of the leaf softmax distributions.

## Experiments

### Cats vs Dogs

The Cats vs Dogs notebook supports both CPU and GPU execution, automatically detects the unpacked Kaggle dataset layout, creates a deterministic stratified validation split, and saves the checkpoint with the highest validation accuracy.

The selected run used:

| Setting | Value |
| --- | --- |
| Images | 96 x 96 RGB |
| Epochs | 100 |
| Batch size | 32 |
| Depth | 1 |
| Feature size | 64 |
| Node hidden size | 16 |
| Learning rate | \(1 \times 10^{-3}\) |
| Validation fraction | 20% |
| Seed | 42 |
| Trainable parameters | 390,469 |

#### Recorded Results

| Feature / hidden / input | Parameters | First 100% training accuracy | Best validation accuracy | Epoch |
| ---: | ---: | ---: | ---: | ---: |
| 128 / 32 / 128 px | Not recorded | Epoch 77 | 82.95% | 90 |
| 64 / 16 / 96 px | 390,469 | Epoch 68 | 84.63% | 62 |

For the selected 64/16 run, validation accuracy peaked before the training run reached 100% accuracy. Validation loss rose later while training loss continued down, demonstrating ordinary overfitting.

#### Cats vs Dogs Size Sweep

All five configurations below reached 100% training accuracy.

| Feature size | Hidden size | Parameters | Train accuracy | Validation accuracy | Validation error |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 16 | 4 | 375,157 | 100.00% | 83.20% | 16.80% |
| 32 | 8 | 379,877 | 100.00% | 84.26% | 15.74% |
| 64 | 16 | 390,469 | 100.00% | 83.57% | 16.43% |
| 128 | 32 | 416,261 | 100.00% | 83.39% | 16.61% |
| 256 | 64 | 486,277 | 100.00% | 83.39% | 16.61% |

The 32/8 model had the lowest validation error and used 2.7% fewer parameters than the selected 64/16 model. It did not show double descent: validation error decreased once and then rose slightly, with no later second improvement.

### CIFAR-10

#### Smoke Profile

The fast smoke profile used:

| Setting | Value |
| --- | --- |
| Epochs | 3 |
| Training images | 4,000 |
| Validation images | 1,000 |
| Batch size | 128 |
| Feature size | 32 |
| Hidden size | 8 |
| Depth | 2 |
| Learning rate | \(2 \times 10^{-3}\) |

The optional CPU capacity sweep ran three 8-epoch configurations on a fixed 3,000-image training subset and 1,000-image validation subset.

| Feature / hidden / depth | Parameters | Train accuracy | Validation accuracy | Validation error |
| ---: | ---: | ---: | ---: | ---: |
| 16 / 4 / 1 | 57,669 | 22.4% | 20.9% | 79.1% |
| 32 / 8 / 2 | 60,635 | 27.1% | 26.9% | 73.1% |
| 64 / 16 / 2 | 68,491 | 30.4% | 28.9% | 71.1% |

No tested capacity reached 99% training accuracy. Therefore, the interpolation threshold was not observed, and this probe did not demonstrate double descent.

#### Baseline Profile

The baseline CIFAR-10 profile used:

| Setting | Value |
| --- | --- |
| Epochs | 25 |
| Training images | 20,000 |
| Validation images | 5,000 |
| Batch size | 128 |
| Feature size | 64 |
| Hidden size | 16 |
| Depth | 2 |
| Learning rate | \(1 \times 10^{-3}\) |
| Trainable parameters | 68,491 |

The compact baseline reached **63.3% training accuracy** and **62.0% test accuracy**. Training and validation curves remained close, showing useful generalization without the severe divergence seen in the memorization run.

#### Intentional CIFAR-10 Overfitting

A larger depth-2 model was trained on a fixed 1,000-image training subset and a separate 1,000-image validation subset.

| Setting | Value |
| --- | --- |
| Epochs | Up to 200, with stopping at the 99.5% target |
| Feature size | 128 |
| Hidden size | 64 |
| Depth | 2 |
| Learning rate | \(2 \times 10^{-3}\) |
| Trainable parameters | 641,323 |

The run reached **99.6% training accuracy at epoch 31**, while validation accuracy remained near 40%. The best-validation checkpoint reached **41.2% test accuracy**. Training loss approached zero while validation loss rose substantially, creating a clear memorization and overfitting demonstration.

## Double-Descent and Size Minimization

Neither experiment produced a complete double-descent curve:

- All Cats vs Dogs capacity settings reached 100% training accuracy, but the observed validation error did not show a later second decrease.
- The CIFAR-10 capacity sweep did not reach the interpolation threshold, so it never entered the strongly overparameterized regime.

A reliable future double-descent study should use six to eight capacities spanning under-parameterized through strongly over-parameterized models, a fixed small training subset, comparable convergence, and multiple random seeds.

For CIFAR-10, the 60,635-parameter model removes 11.5% of parameters relative to the 68,491-parameter model while losing 2.0 validation points. It is reasonable as a compact alternative only if that accuracy loss is acceptable.

## Routing and Visualization

The project includes several interpretation tools:

- Learning curves for training and validation accuracy/loss.
- CIFAR-10 example predictions, leaf reach probabilities, and leaf class predictions.
- Gradient saliency of routing evidence with respect to input images.
- Cats vs Dogs pre-sigmoid routing-logit saliency to avoid saturation from extremely confident sigmoid probabilities.
- Visualization of first-layer learned CNN filters.

The Cats vs Dogs map highlights image regions that influence the root router. In CIFAR-10, soft routing is evaluated at every node; final leaf contributions are obtained from each leaf's class distribution and each leaf's path probability.

These maps are sensitivity explanations, not spatial receptive fields of the routing MLPs themselves, and are not causal object masks. CIFAR-10 saliency maps are diffuse in the compact low-resolution setting and should not be interpreted as precise segmentation.

## Running the Notebooks

### Colab

1. Open the relevant notebook in Google Colab.
2. Enable a GPU runtime if a faster run is required.
3. Mount Google Drive or upload the Cats vs Dogs archive for the Cats vs Dogs notebook.
4. Run the setup cells and install/use:
   - PyTorch
   - torchvision
   - NumPy
   - pandas
   - Matplotlib
   - Pillow
   - scikit-learn
5. In the CIFAR-10 notebook, select `PROFILE = "smoke"`, `"baseline"`, or `"gpu"`.
6. Set the optional sweep flags before running the corresponding sweep sections.

The CIFAR-10 notebook downloads CIFAR-10 through `torchvision.datasets.CIFAR10`.

### Local Environment

An isolated Python environment and Jupyter/Colab runtime are sufficient. Core packages include:

```text
torch
torchvision
numpy
pandas
matplotlib
pillow
scikit-learn
tqdm
```

The Cats vs Dogs notebook uses `/content/data` for its default Colab dataset root, but its dataset-root detection function searches for common Kaggle directory layouts. The CIFAR-10 notebook uses a fixed seed (`42`) and a deterministic validation split.

## Saved Checkpoints

The `cifar10-checkpoints/` directory contains the saved best CIFAR-10 checkpoints used during experimentation:

- `baseline_best.pt`
- `cap_f16_h4_d1_best.pt`
- `cap_f32_h8_d2_best.pt`
- `cap_f64_h16_d2_best.pt`
- `overfit_30min_best.pt`

Checkpoint contents include model state where applicable and should be loaded with the matching architecture configuration.
