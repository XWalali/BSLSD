# BSLSD: A Bimodal Sea–Land Segmentation Dataset for Complex Coastal Scenes

**English** | [简体中文](README_zh.md)

BSLSD is a benchmark of co-registered **Sentinel-1 SAR** and **Sentinel-2 optical** image pairs with pixel-level **binary sea–land masks**, built for sea–land segmentation along complex coastlines. It covers tidal flats, narrow channels, and engineered shorelines, and deliberately retains cloud-affected optical samples so that methods can be evaluated under cloud cover.

This repository accompanies the paper:

> X. Wang, J. Li, Y. Qing, Y. Zhao, and K. Qi, "Sea–Land Segmentation through Global Semantic Guidance and Local Boundary Refinement in SAR–Optical Fusion," *(under review)*.

## Contents

- [Highlights](#highlights)
- [Dataset Overview](#dataset-overview)
- [Study Areas](#study-areas)
- [Data Collection and Preprocessing](#data-collection-and-preprocessing)
- [Annotation Protocol](#annotation-protocol)
- [Data Split](#data-split)
- [Directory Structure and Data Format](#directory-structure-and-data-format)
- [Download](#download)
- [Benchmark Results](#benchmark-results)
- [License and Terms of Use](#license-and-terms-of-use)
- [Citation](#citation)
- [Acknowledgements](#acknowledgements)
- [Contact](#contact)

## Highlights

- **Paired SAR–optical data**: Sentinel-1 (VV, VH) and Sentinel-2 (RGB) patches, co-registered at the pixel level.
- **Dedicated sea–land annotations**: binary masks for complex coastal scenes, rather than general land-cover or surface-water labels.
- **Two contrasting coasts**: the muddy, heavily engineered Ji-Jin coast and the irregular, rocky Fujian coast.
- **Cloud-aware**: approximately 32% of samples have cloud-affected optical imagery.
- **Leakage-controlled split**: training, validation, and test sets are separated by non-overlapping spatial blocks.

## Dataset Overview

| Item                                | Description                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Task                                | Binary sea–land semantic segmentation                                                                   |
| Number of samples                   | 824 co-registered image pairs                                                                           |
| Patch size                          | 256 × 256 pixels                                                                                        |
| Spatial resolution                  | 10 m                                                                                                    |
| Acquisition period                  | September–October 2016                                                                                  |
| SAR source                          | Sentinel-1A, Interferometric Wide (IW) swath mode, Ground Range Detected (GRD), VV and VH polarizations |
| Optical source                      | Sentinel-2 Level-1C, RGB bands                                                                          |
| Label                               | Binary sea–land mask                                                                                    |
| Maximum SAR–optical acquisition gap | 3 days                                                                                                  |
| Cloud-affected optical samples      | ≈ 32%                                                                                                   |
| Regions                             | Ji-Jin coast (Hebei–Tianjin) and Fujian coast, China                                                    |
| Split (train / val / test)          | 674 / 75 / 75 (≈ 8:1:1)                                                                                 |

**Comparison with related datasets.** Existing coastal datasets are mostly optical-only or SAR-only; existing paired SAR–optical datasets (e.g., SEN1-2, SEN12MS, QXS-SAROPT, WHU-OPT-SAR, OpenEarthMap-SAR, S1S2-Water) target scene classification, land-cover mapping, or general surface-water mapping. BSLSD combines paired Sentinel-1/2 data with dedicated binary sea–land masks for complex coastal scenes. See Table I of the paper for the full comparison.

## Study Areas

| Region                              | Characteristics                                                                                                                                                                                |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ji-Jin coast (Hebei–Tianjin border) | Low-lying, muddy shorelines with broad intertidal flats and river deposits shaped by tides, sediment transport, and engineering. Ports, reclaimed land, and artificial embankments are common. |
| Fujian coast                        | Irregular rocky shorelines with bays, headlands, islands, reefs, and narrow channels.                                                                                                          |

Together, the two regions provide examples of both engineered and natural boundaries under different cloud conditions.

## Data Collection and Preprocessing

1. VV and VH channels were extracted from Sentinel-1 GRD products, and RGB bands from Sentinel-2 Level-1C products. Paired acquisitions are at most 3 days apart.
2. Sentinel-1 imagery was processed in the Sentinel Application Platform (SNAP) with the following steps, in order: orbit correction, thermal noise removal, radiometric calibration, speckle filtering, terrain correction, and decibel conversion.
3. The processed SAR imagery and the Sentinel-2 imagery were georeferenced and co-registered, at a spatial resolution of 10 m.
4. Samples with severe geometric distortion or registration errors were excluded.
5. The paired images were cropped into 256 × 256-pixel patches, then annotated and split (see below).
6. Cloud-affected optical images were retained.

All images were acquired between September and October 2016.

## Annotation Protocol

Both modalities were interpreted together during annotation. In clear or lightly clouded scenes, the shoreline was delineated mainly from optical spectral contrast and texture. Under heavy cloud, paired Sentinel-1 backscatter and cloud-free optical imagery acquired at nearby dates served as additional references.

Three rules govern ambiguous features:

1. Structures connected to the mainland (coastal roads, port terminals, waterfront buildings, breakwaters) are labeled **land**.
2. Floating aquaculture infrastructure (rafts, fish cages, net enclosures) is labeled **sea**.
3. In intertidal flats and other transition zones, including areas of mixed light and shadow, the boundary is delineated using the tidal conditions and the optical or radar evidence at acquisition time.

**Label values:** land = **255**, sea = **0**.

## Data Split

To limit spatial leakage, each study area was divided into non-overlapping spatial blocks, each spanning an 8 × 8 grid of 256 × 256-pixel patch locations. Each block was assigned to exactly one split.

| Split      | Samples |
| ---------- | -------:|
| Train      | 674     |
| Validation | 75      |
| Test       | 75      |
| **Total**  | **824** |

## Directory Structure and Data Format

```
BSLSD/
├── train/
│   ├── label/    # binary sea–land masks (land = 255, sea = 0)
│   ├── opt/      # Sentinel-2 optical patches (RGB)
│   ├── vv/       # Sentinel-1 VV-polarization patches
│   └── vh/       # Sentinel-1 VH-polarization patches
├── valid/
│   ├── label/
│   ├── opt/
│   ├── vv/
│   └── vh/
└── test/
    ├── label/
    ├── opt/
    ├── vv/
    └── vh/
```

Each sample consists of one optical patch (`opt`), one VV patch (`vv`), one VH patch (`vh`), and one binary mask (`label`). All files are stored in `.tif` format, and corresponding files in the four folders share the same file name.

## Download

BSLSD is distributed through two mirrors with identical content.

| Mirror        | Link                                                                                                                                                                         | Access code | Size   |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ------ |
| Baidu Netdisk | [https://pan.baidu.com/s/1xzXZ8aHJL8mqSo211qmmBQ?pwd=ct5p](https://pan.baidu.com/s/1xzXZ8aHJL8mqSo211qmmBQ?pwd=ct5p)                                                         | `ct5p`      | 281 MB |
| Google Drive  | [https://drive.google.com/drive/folders/1ZYxfsNBhTKog28hTLm1dC-e739iUyYSk?usp=sharing](https://drive.google.com/drive/folders/1ZYxfsNBhTKog28hTLm1dC-e739iUyYSk?usp=sharing) | —           | 281 MB |

If a link is unavailable, please open an issue or contact the corresponding author.

## Benchmark Results

All methods were trained and tested on the BSLSD split above. Results for GLBR-Net are the mean over five runs. The table lists the proposed method and the strongest baseline in each input setting; the full comparison of eight baselines is given in Table II of the paper.

| Method                              | Input         | mIoU (%)  |
| ----------------------------------- | ------------- | ---------:|
| DBENet (best optical-only baseline) | Optical       | 89.65     |
| MGFNet (best SAR–optical baseline)  | SAR + Optical | 94.93     |
| **GLBR-Net (ours)**                 | SAR + Optical | **96.01** |

## License and Terms of Use

- The original imagery comes from Copernicus Sentinel-1 and Sentinel-2 missions, which are provided under the Copernicus free, full, and open data policy. Users must acknowledge the source: *"Contains modified Copernicus Sentinel data [2016]"*.
- The annotations and the dataset organization created by the authors are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- BSLSD is intended for research use. If you use it, please cite the paper below.

## Citation

The accompanying paper is currently under review. Until it is published, please cite the dataset as follows. This section will be updated with the full reference of the paper after publication.

```bibtex
@misc{wang2026bslsd,
  title        = {{BSLSD}: A Bimodal Sea--Land Segmentation Dataset for Complex Coastal Scenes},
  author       = {Wang, Xin and Li, Jing and Qing, Yaxian and Zhao, Yiming and Qi, Kunlun},
  year         = {2026},
  howpublished = {\url{https://github.com/XWalali/BSLSD}},
  note         = {Dataset. The accompanying manuscript is under review}
}
```

## Acknowledgements

This work was supported in part by the National Key R&D Program of China under Grant 2024YFB3908600 and in part by the Open Fund of Hubei Luojia Laboratory under Grant 250100014. We thank the European Space Agency and the Copernicus Programme for providing Sentinel-1 and Sentinel-2 data.

## Contact

For questions about the dataset, please open an issue in this repository. Corresponding author: Kunlun Qi, School of Geography and Information Engineering, China University of Geosciences, Wuhan.
