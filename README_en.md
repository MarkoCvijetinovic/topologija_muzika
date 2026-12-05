# Applying Topological Methods to Neural Networks for Musical Audio Analysis

## Introduction

This project investigates the application of **persistent topology** to the analysis of musical audio signals, with the aim of extracting global structural information from audio representations that standard convolutional approaches may not readily capture.

By applying **persistent homology** to mel spectrograms, we analyse the topological properties of a signal across different filtration thresholds. This allows us to extract features such as connected components and holes, which describe the signal's structure at multiple scales.

The resulting topological information provides a stable and robust description of audio signals and forms the basis for its potential integration with convolutional neural networks.

## Audio Signal Transformation

First, the audio recording is transformed into a log-mel spectrogram. A spectrogram is a two-dimensional representation of a signal in which the horizontal axis corresponds to time, the vertical axis to frequency, and colour intensity indicates signal energy.

This representation allows us to treat the audio signal as a matrix suitable for subsequent topological analysis.

## Spectrogram Filtration and Cubical Complexes

After computing the log-mel spectrogram, we define a filtration process to analyse the signal's topological structure at different levels.

The spectrogram can be viewed as a discrete two-dimensional function on a pixel grid, where each pixel corresponds to a cell of a cubical complex with an associated intensity value.

Introducing a threshold produces a sequence of spectrogram subsets:

- For each threshold, we consider the set of pixels whose values exceed that threshold.
- As the threshold changes, the resulting filtration changes the topology of the space under consideration.

Throughout this process, we track two fundamental topological quantities:

- **β₀** — the number of connected components.
- **β₁** — the number of holes.

These quantities allow us to analyse the spectrogram's global structure across different filtration levels.

## Persistent Homology

Persistent homology tracks the evolution of topological features throughout a filtration. Rather than examining the structure at a single fixed threshold, we analyse how topological features appear and disappear as the threshold changes.

Each topological feature is characterised by:

- Its **birth**, when it first appears.
- Its **death**, when it disappears.

These birth–death pairs form a **persistence diagram**, which provides a compact summary of both short-lived and persistent structures in the signal.

## Persistence Diagrams

A persistence diagram consists of points in two-dimensional space, with each point representing a topological feature.

- Features close to the diagonal correspond to short-lived structures (often associated with noise).
- Features far from the diagonal correspond to more persistent structures.

A persistence diagram therefore offers a compact, multiscale description of an audio signal's topological structure.

## Persistence Landscapes

To use the information contained in persistence diagrams in machine-learning models, we must convert it into a vector representation.

In this project, we use **persistence landscapes**, which transform persistence diagrams into numerical vectors of fixed dimension. This representation makes it possible to integrate topological information directly into neural networks.

Persistent homology complements conventional convolutional features by capturing robust topological properties that are relatively insensitive to local perturbations. Combining CNN features with topological features therefore offers a complementary approach to representing audio signals for classification tasks.
