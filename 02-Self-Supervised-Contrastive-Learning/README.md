# Self-Supervised Contrastive Learning — Study Outline

This folder contains a study outline for learning image representations from unlabelled data. The topics include SimCLR, BYOL and MoCo.

## Concepts

- Positive and negative image pairs.
- Augmentation strategies for image views.
- Contrastive objectives such as NT-Xent.
- Momentum encoders and target networks.
- Linear evaluation and downstream fine-tuning.

## Current status

This directory currently contains this README only. The training scripts, datasets, checkpoints, distributed-training setup and export utilities described in the earlier version are not present. The sample commands below the previous documentation were not runnable from this directory.

The batch sizes and training durations in the earlier examples were illustrative settings, not completed experiments. No representation-quality or downstream-accuracy result is claimed.

## Suggested first implementation

Start with a small image dataset and a single-GPU SimCLR baseline. Record augmentations, batch size, temperature, training epochs and random seed. Evaluate the learned representation with a linear classifier on a held-out split before comparing methods.

This is a learning plan, not a completed self-supervised training framework.
