# Prior-Knowledge-Guided Transformer-Model-Based Synthesis for Active S-Parameter Extrapolation in Linear Antenna Arrays

[![Paper](https://img.shields.io/badge/IEEE_TAP-Accepted-blue)](https://doi.org/10.1109/TAP.2026.3661752)
[![Field](https://img.shields.io/badge/Field-Antenna_Design-orange)](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=8)
[![Tech](https://img.shields.io/badge/Tech-Deep_Learning-green)](https://pytorch.org/)

This repository contains the official implementation of the paper:  
[cite_start]**"Prior-Knowledge-Guided Transformer-Model-Based Synthesis for Active S-Parameter Extrapolation in Linear Antenna Arrays"**[cite: 6].  
[cite_start]Published in *IEEE Transactions on Antennas and Propagation*[cite: 1, 43].

## 📖 Project Overview
[cite_start]This project introduces a physics-augmented deep learning framework for the efficient extrapolation and synthesis of active S-parameters and full S-parameter matrices in large-scale linear antenna arrays[cite: 8, 816]. [cite_start]By bridging electromagnetic (EM) theory with Transformer-based sequence-to-sequence learning, the method enables rapid characterization of massive arrays using data from smaller configurations[cite: 10, 12, 79].

### Key Innovations
* [cite_start]**Sequence-to-Sequence Modeling**: Formulates the mapping between excitations and reflections as a Transformer task, enabling scalability to variable-length arrays[cite: 75, 78, 97].
* **Prior-Knowledge Integration**:
    * [cite_start]**Modified S-Parameter Matrix**: Resolves the mismatch between Transformer causality constraints and bidirectional mutual coupling by using a reconstructed upper-triangular matrix[cite: 239, 248, 277].
    * [cite_start]**Amplitude-Only Strategy**: Decomposes complex-valued EM problems into efficient real-valued models for faster training and physical consistency[cite: 312, 313, 357].
* [cite_start]**Subarray-Based Synthesis**: Leverages overlapping subarrays to generalize from training data (< 20 elements) to large-scale arrays (30+ elements) without model retraining[cite: 13, 439, 452, 481].

---

## 🚀 Key Advantages
* [cite_start]**Extreme Efficiency**: Achieves inference for a 35-element array in **2.9 minutes**, compared to **52.3 minutes** for full-wave simulation[cite: 638, 706].
* [cite_start]**High Accuracy**: Maintains a mean absolute error (MAE) of $1.0 \times 10^{-4}$ for full S-parameter matrix prediction[cite: 449, 647].
* [cite_start]**Robust Generalization**: Validated across diverse radiating elements, including dipole, slot, and patch arrays in both E-plane and H-plane orientations[cite: 711, 719, 722].
* [cite_start]**Experimental Verification**: Performance confirmed through measurements of fabricated 30-element printed dipole array prototypes[cite: 14, 83, 755, 812].

---

## 🛠️ Model Architecture
[cite_start]The architecture comprises a stack of four Transformer blocks, each utilizing multi-head self-attention and positional encoding to capture long-range dependencies between array elements[cite: 211, 214, 215].
* [cite_start]**Parameters**: 1.4 million training parameters[cite: 217].
* [cite_start]**Optimization**: Trained with cross-entropy loss and the Adam optimizer[cite: 216, 290].

---

## 📊 Performance Benchmark
| Method | 25-Element Array | 30-Element Array | 35-Element Array | Computing Setup |
| :--- | :--- | :--- | :--- | :--- |
| **Full-Wave (CST)** | 14.6 min | 27.4 min | 52.3 min | [cite_start]NVIDIA Quadro GV100 [cite: 638, 705] |
| **This Work** | **2.9 min** | **2.9 min** | **2.9 min** | [cite_start]NVIDIA RTX 4090 [cite: 638, 705] |

---

## 📜 Citation
If you find this work helpful for your research, please cite our paper:

```bibtex
@ARTICLE{Liu2026TAP,
  author={Liu, Peiqin and Chen, Zhi Ning},
  journal={IEEE Transactions on Antennas and Propagation}, 
  title={Prior-Knowledge-Guided Transformer-Model-Based Synthesis for Active S-Parameter Extrapolation in Linear Antenna Arrays}, 
  year={2026},
  doi={10.1109/TAP.2026.3661752}}
