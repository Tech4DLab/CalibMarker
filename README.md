# Marker-Based Extrinsic Calibration for Multi-Camera 3D Reconstructions

Project Page: [Tech4Diet](https://tech4d.ua.es/) \
Full Paper: [Link](https://arxiv.org/abs/2505.02539)

## License 

Software Copyright License for non-commercial scientific research purposes.

## 🎯 Abstract

3D reconstruction using multi-camera RGB-D systems critically depends on precise extrinsic calibration to achieve proper alignment between captured views. In this paper, we introduce an iterative extrinsic calibration method that leverages the geometric constraints provided by a three-dimensional marker, a cube of known geometry, to estimate the relative poses of the cameras. Our proposed approach segments and refines the visible marker planes through clustering, regression analysis, and iterative reassignment, and estimates the rigid transformations between cameras from the centre and the face normals of the fitted cube. We evaluate the method in both a controlled environment and a practical real-world setting within the Tech4Diet project, aimed at modeling the physical progression of patients undergoing nutritional treatments. Experimental results show that the alignment error of the reconstructed marker depends on the number of marker positions used during calibration, and that tuning the hyperparameters of the method reduces the mean angular error from 1.02$^\circ$ to 0.75$^\circ$ on the calibration data. In a comparison with five registration-based methods, the proposed method obtained the lowest pairwise and cube fitting errors and an edge length error of 2.71 mm. On synthetic data with known ground truth, it calibrated all the cameras of the booth with 15 - 25 captures, compared with 75 - 80 for checkerboard-based and ChArUco-based calibrations, and obtained the lowest rotation error in the noisy scenarios.

<p align="center">
  <img src="./Figures/Pipeline.png" />
</p>

## Content
The provided code has been tested with Matlab R2018b on Ubuntu 20.04.6.

Dataset Sample: [Tech4Diet Cubes Dataset]([https://1024terabox.com/s/181hQTt6sw1xjKRGTbi3uMQ](https://zenodo.org/records/25781525))

### Usage

Place the download dataset in the root folder
```bash
    $PATH_TO_REPO/
    ├── Code
    ├── Dataset
    │   ├── R1H2
    │   ├── R3H2
    │   ├── R4H2
    │   ├── R34
```
Then, follow these steps:

1. Execute FeatureExtraction.m to identify and extract markers from the captured data.
2. Execute Calibration.m to perform calibration and generate the calibration matrix.

## 🤝 Aknoledgments

This work has been funded by the Spanish State Research Agency (AEI) through the grant PID2023-149562OB-I00, awarded by the MCIN/AEI/10.13039/501100011033, as well as by the consolidated group project CIAICO/2022/132 "AI4Health", financed by the Government of the Valencian Community.

## 🔗 CItation

--

## Contact

For questions or commercial licensing (and all related questions for business applications), please contact:
- [nahuel.garcia@ua.es](mailto:nahuel.garcia@ua.es)
- [fuster@ua.es](mailto:fuster@ua.es)
- [jazorin@ua.es](mailto:jazorin@ua.es)

