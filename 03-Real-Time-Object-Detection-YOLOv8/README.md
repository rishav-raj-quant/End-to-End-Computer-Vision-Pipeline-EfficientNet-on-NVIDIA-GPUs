# YOLOv8 Inference Example

This folder contains a Python script intended to run YOLOv8 inference on an image, video file or webcam source.

## Current file

- `yolov8_inference.py` — argument parsing, model loading, video capture and inference flow.

## Requirements

The script imports OpenCV, NumPy, PyTorch and Ultralytics. Install compatible versions for your Python and CUDA environment before running it.

## Current limitation

The script imports `yolov8_utils.draw_boxes`, but that utility module is not present in this folder. As a result, the current script will fail at import time until the helper is added or the import and drawing code are replaced.

The earlier README also described export scripts, TensorRT and Triton deployment commands. Those helper scripts and deployment configuration are not present here, so those features should be treated as possible extensions rather than implemented functionality.

## Next steps

Add the missing drawing utility, test on a small local image first, and then check video and webcam handling. Record device, model variant, image size and measured FPS when publishing performance results.
