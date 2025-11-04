# Caffe Fork for iGait Pipeline

This is a fork of [CMU's Caffe](https://github.com/CMU-Perceptual-Computing-Lab/caffe) with modifications to support CUDA 12.8 for the iGait pipeline.

## Modifications

This fork includes the following changes from the upstream Caffe repository:

### CUDA 12.8 Compatibility
- Updated CMake minimum version from 2.8.7 to 3.5 for modern CMake compatibility
- Modified CUDA architecture detection to support Ampere and newer GPU architectures
- Updated build configuration for CUDA 12.8 compatibility
- Added support for compute capabilities 8.0, 8.6, 8.9, and 9.0

### Modified Files
- `CMakeLists.txt` - Updated CMake minimum version requirement
- `cmake/Cuda.cmake` - Enhanced CUDA architecture detection for modern GPUs

## Building

This fork is designed to be built as a dependency of OpenPose within a Singularity/Apptainer container for the iGait pipeline. For build instructions, see the parent repository: [igait-openpose](https://github.com/hiibolt/igait-openpose)

## Upstream

This repository is forked from:
- **Upstream**: [CMU-Perceptual-Computing-Lab/caffe](https://github.com/CMU-Perceptual-Computing-Lab/caffe)
- **Base Commit**: 1807aada - "Added Ampere arch's (CUDA11)"
- **Branch**: igait-cuda12
- **Purpose**: Deep learning framework for pose estimation in the iGait pipeline

## Related Repositories

- [igait-pipeline](https://github.com/hiibolt/igait-pipeline) - Main iGait pipeline
- [openpose-igait](https://github.com/hiibolt/openpose-igait) - Modified OpenPose
- [pybind11-igait](https://github.com/hiibolt/pybind11-igait) - Pinned pybind11 version

## License

This fork maintains the same license as the upstream Caffe repository. See [LICENSE](LICENSE) for details.
