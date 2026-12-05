# Topology-Augmented Neural Networks for Music Genre Classification

This project investigates the integration of **topological data analysis (TDA)** and **deep learning** for musical audio classification. Specifically, it explores whether persistent homology can provide complementary structural information to features learned by conventional convolutional neural networks (CNNs).

By computing persistent homology directly on two-dimensional log-mel spectrograms and incorporating the resulting persistence landscapes into a neural classifier, we investigate the contribution of multiscale topological features to music genre classification.

Preliminary experiments show improvements of **3.5 and 4.6 percentage points** in mean classification accuracy over a conventional CNN baseline on four-genre and six-genre classification tasks, respectively.

Developed as part of the *Applied Topology in Computer Science* course at the Faculty of Mathematics, University of Belgrade.

[Implementation and experiments](main.ipynb) | [Serbian version](README_srb.md)

## Motivation and Relation to Previous Work

This project is inspired by [previous research on integrating persistent homology into neural networks for audio classification](https://arxiv.org/abs/1608.07373).

The original approach computes persistence landscapes from one-dimensional CNN filter outputs, considering zero-dimensional homology (H₀).

Rather than directly reproducing the original architecture, this project explores an alternative approach in which persistent homology is computed directly on two-dimensional log-mel spectrograms. This allows us to incorporate both:

- **H₀:** connected components.
- **H₁:** holes in the time–frequency representation.

The objective is to investigate whether these topological descriptors provide useful complementary information to conventional convolutional features.

## Methodology

### 1. Audio Signal Representation

Audio recordings are transformed into log-mel spectrograms using Librosa.

A spectrogram represents the distribution of signal energy across time and frequency, allowing musical audio to be treated as a two-dimensional scalar field suitable for topological analysis.

The spectrograms are computed using:

- Sampling rate: 22,050 Hz.
- FFT window size: 2,048 samples.
- Hop length: 512 samples.
- Number of mel frequency bins: 128.

### 2. Filtration and Cubical Complexes

The spectrogram is represented as a cubical complex, with filtration values determined by pixel intensities.

As the filtration threshold varies, connected components and holes appear, merge or disappear. Their evolution provides information about the structure of the spectrogram across multiple intensity levels.

The notebook also includes an interactive filtration visualisation, illustrating how the Betti numbers β₀ and β₁ evolve throughout the process.

### 3. Persistent Homology

Persistent homology records the birth and death of topological features throughout the filtration.

The resulting persistence diagrams describe the evolution of connected components (H₀) and holes (H₁). Features with greater persistence represent structures that survive across a wider range of filtration thresholds.

Persistent homology is computed using cubical complexes implemented in GUDHI.

### 4. Persistence Landscapes

Since persistence diagrams contain a variable number of birth–death pairs, they cannot be directly incorporated into conventional neural network layers.

We transform the diagrams into persistence landscapes, obtaining fixed-dimensional numerical representations of the topological features.

Intervals with infinite endpoints are excluded from this transformation.

The resulting representations are used as additional inputs to the neural classifier.

### 5. Topology-Augmented Neural Network

Two neural network architectures are implemented in PyTorch:

**Baseline CNN**

A conventional convolutional neural network extracts features from the log-mel spectrogram and passes the resulting representation to a fully connected classifier.

**Persistence-augmented CNN (PCNN)**

The extended architecture contains two feature extraction branches:

- A convolutional branch that learns features directly from the spectrogram.
- A topological branch that projects persistence landscape representations into a lower-dimensional feature space.

The resulting feature vectors are concatenated and passed to a fully connected classifier.

This architecture allows the network to combine learned convolutional representations with explicitly computed multiscale topological descriptors.

## Experimental Evaluation

The models are evaluated on musical genre classification tasks involving four and six genres, with approximately 100 recordings per genre.

The evaluation uses a stratified 70/30 training/test split. Both models are trained using the Adam optimiser and cross-entropy loss.

To account for stochastic variation during training, each experiment is repeated five times.

### Results

Mean classification accuracy and standard deviation across five runs:

| Classification task | Baseline CNN | PCNN | Improvement |
|---|---:|---:|---:|
| Four genres | 88.0 ± 1.94% | **91.5 ± 1.43%** | +3.5 pp |
| Six genres | 72.8 ± 1.45% | **77.4 ± 2.50%** | +4.6 pp |

The four-genre experiment uses pop, metal, country and classical music recordings.

Although the conventional CNN occasionally performs better in individual runs, the topology-augmented architecture achieves higher mean accuracy in the reported experiments.

### Discussion and Limitations

These preliminary results suggest that persistence landscapes may capture structural information complementary to conventional convolutional features.

The improvement is greater in the reported six-genre experiment, although further experiments would be required to establish whether this behaviour generalises to more challenging classification tasks.

The relatively small dataset, limited number of experimental runs and differences in model capacity restrict the conclusions that can be drawn from these results.

Potential directions for further investigation include:

- Independent evaluation of H₀ and H₁ features.
- Parameter-matched baseline architectures.
- Alternative persistence diagram representations.
- Jointly learned topological and convolutional features.
- Evaluation on larger datasets and multiple data splits.

## Implementation

The complete implementation, mathematical visualisations, training procedure and experimental results are provided in [main.ipynb](main.ipynb).

The project uses Python and the following main libraries:

- PyTorch — neural network implementation and training.
- GUDHI — persistent homology and persistence landscapes.
- Librosa — audio processing.
- NumPy and Pandas — numerical computations and data preparation.
- SciPy and scikit-image — image processing and topological visualisation.
- scikit-learn — dataset splitting.
- Matplotlib — visualisation.

## References

- [Original research on persistent homology and neural networks for audio classification](https://arxiv.org/abs/1608.07373)
- Bubenik, P. (2015). *Statistical Topological Data Analysis Using Persistence Landscapes*. Journal of Machine Learning Research, 16, 77–102.
- [GUDHI documentation](https://gudhi.inria.fr/)
