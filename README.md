# Computer Vision Experiments: EfficientNet and YOLOv8

This repository groups several computer-vision experiments and scripts. The main areas are image augmentation, EfficientNet training, model evaluation, inference helpers and a YOLOv8 video/image inference example.

## Main files

- `01_Data_Augmentation_Pipeline.py` — image augmentation utilities.
- `02_EfficientNet_Training_Pipeline.py` — an EfficientNet training class with mixed-precision support.
- `03_Model_Evaluation_Metrics.py` — classification metric calculations.
- `04_Inference_Optimization.py` — batch inference and dynamic quantisation examples.
- `applications/ImageClassificationAPI.py` — a small FastAPI image-classification example.
- `03-Real-Time-Object-Detection-YOLOv8/yolov8_inference.py` — an image/video/webcam inference script.
- `colab_notebooks/` — notebook versions of selected experiments.

## Current scope and limitations

These are separate experiments, not yet one integrated end-to-end platform. The repository contains an EfficientNet implementation; a complete Vision Transformer training pipeline is not present in the current tree.

The image-classification API currently uses a pretrained EfficientNet model and placeholder labels such as `class_0`; it does not load a project-specific fine-tuned checkpoint or the human-readable ImageNet label map. It also defaults to CUDA, so a CPU-only environment needs an explicit device adjustment.

The evaluation module currently reports accuracy, macro precision, macro recall and macro F1. The README previously mentioned AUC, Triton serving and production deployment, but those are not implemented as a complete workflow here.

The YOLOv8 script imports a local `yolov8_utils` module that is not currently in the repository. Its documented export and Triton helper commands are also not included, so that part needs additional work before the full set of examples can run.

## Environment

The scripts use PyTorch, torchvision, scikit-learn, NumPy and related image-processing packages. GPU-specific paths require a compatible NVIDIA GPU, CUDA and matching PyTorch installation. Check each script's imports and arguments before running it.

## Next steps

1. Add a tested dataset and a clear class-label mapping.
2. Make device selection work on both CPU and CUDA.
3. Add tests for preprocessing, training and evaluation.
4. Add the missing YOLO utility module or simplify the inference script.
5. Record accuracy and latency only from reproducible runs, including hardware and batch size.

This repository is for learning and experimentation. No production deployment or performance benchmark is claimed.
