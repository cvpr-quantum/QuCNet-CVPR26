# QuCNet

**Quantum Deep Learning Driven Multi-Circuit Network for Remote Sensing Image Classification**

QuCNet is a hybrid quantum--classical deep learning framework designed for efficient remote sensing image classification. The model integrates a lightweight convolutional feature extractor with multiple parallel trainable quantum circuits to improve feature representation while maintaining a compact parameter budget.

## Overview

QuCNet is developed for satellite and aerial image classification tasks where models must handle variations in spatial scale, illumination, texture, and scene complexity. The framework combines classical feature extraction with quantum-enhanced feature transformation using trainable quantum circuits.

The main components of QuCNet are:

- **Scaled Feature Extractor (SFE):** A lightweight CNN-based encoder that extracts compact image features.
- **Trainable Quantum Circuit (TQC):** A set of parallel 4-qubit quantum circuits used for quantum feature transformation.
- **Hybrid Cyclic Weight Sharing (HCWS):** A parameter-sharing strategy that reduces quantum parameter redundancy while preserving expressibility.
- **Quantum Collapse Module (QCM):** A measurement-based module that converts quantum outputs into classical features for final classification.

## Key Features

- Hybrid quantum--classical architecture for remote sensing image scene classification.
- Sixteen parallel 4-qubit trainable quantum circuits.
- Compact design with a low parameter count.
- Expressibility-guided circuit design.
- Evaluation across multiple remote sensing and smoke detection datasets.
- Hardware-oriented validation using IBM Quantum backends.

## Datasets

The paper evaluates QuCNet on several benchmark datasets, including:

- AID
- AIDER
- UC Merced Land Use Dataset
- NWPU-RESISC45
- EuroSAT
- IIITDMJ Smoke
- USTC SmokeRS

## Code Availability

We will soon upload the source code, training scripts, evaluation scripts, and reproducibility instructions for QuCNet.

Please stay tuned for updates.

## Citation

If you find this work useful, please cite our paper:

```bibtex
@inproceedings{qucnet2026,
  title     = {QuCNet: Quantum Deep Learning Driven Multi-Circuit Network for Remote Sensing Image Classification},
  author    = {Komal and Mukul Gupta and Saumya Singh and Santosh Kumar Vipparthi and C. C. Reddy and Subrahmanyam Murala},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  year      = {2026}
}
```

## Contact

For questions or updates, please contact the authors.
