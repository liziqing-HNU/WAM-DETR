<p align="center">
  <img src="docs/assets/logo.svg" width="168" alt="WAM-DETR logo">
</p>

<h1 align="center">WAM-DETR</h1>

<p align="center">
  <b>A Weakly Aligned Multimodal DETR for 3D Building Reconstruction<br>
  from VHR Optical Images and Time-Series InSAR Data</b>
</p>

<p align="center">
  <a href="https://liziqing-hnu.github.io/WAM-DETR/"><img src="https://img.shields.io/badge/Project%20page-Live-0A7EA4" alt="Project page"></a>
  <a href="#citation"><img src="https://img.shields.io/badge/Paper-coming%20soon-lightgrey" alt="Paper"></a>
  <a href="#cm3d-dataset"><img src="https://img.shields.io/badge/Dataset-CM3D-orange" alt="CM3D"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey" alt="CC BY-NC 4.0"></a>
</p>

<p align="center">
  Yun Zhou, Ziqing Li<sup>*</sup>, Guang Pu, Yizhao Huang, Shuang Cao<br>
  Hunan University
</p>

---

WAM-DETR reconstructs buildings in 3D (roof outline, roof-to-footprint offset and height) from a VHR optical
image and a time series of SAR images.  Because the two modalities are only weakly aligned, it fuses them per
building instance rather than per pixel.

## News

- **2026-12** &nbsp; Repository created and [project page](https://liziqing-hnu.github.io/WAM-DETR/) launched.
- **coming soon** &nbsp; CM3D miniset.
- **after acceptance** &nbsp; Code and the full CM3D dataset.

## Architecture

<p align="center">
  <img src="docs/assets/architecture.png" width="900" alt="WAM-DETR architecture">
</p>

Overview of WAM-DETR.  (a) Network architecture, with the optical window outlined by a dashed yellow box and the
range anchors marked by red dots.  (b) A decoder layer after the first, with gold and white dots indicating the
centres of the joint bounding box and the footprint.  (c) The SAR and optical multi-scale encoders.

| module | role |
|---|---|
| OME | optical multi-scale encoder: ResNet-50 (fMoW GASSL weights) and MaskDINO's deformable pixel decoder; the building queries are drawn from its features |
| SME | SAR multi-scale encoders: one for the interferometric pairs, one for the intensity statistics; ResNet-18 behind a stride-1 stem, a one-layer deformable encoder each |
| WID | weakly aligned instance decoder: every layer refines the queries on the optical features, then reads SAR evidence through RASI |
| FPL | footprint localisation: each query's footprint centre from its box and predicted offset, where RASI starts reading |
| RASI | range-aware SAR evidence injection: per query, samples at height anchors along the range direction from the predicted footprint centre, gated into the query |
| BRM | building reconstruction module: roof mask, roof-to-footprint offset, height |

## CM3D dataset

CM3D pairs VHR optical images with a COSMO-SkyMed SAR time series over Changsha, China (263 km², 75,647
buildings).  Every building is labelled with its roof outline, roof-to-footprint offset and height.

```
CM3D/
├── opt/      optical windows (RGB, 0.5 m, 768 × 768 px)
├── sar/      COSMO-SkyMed intensity (mean sigma0, amplitude dispersion)
├── insar/    COSMO-SkyMed interferometric pairs and coherence
├── anno/     building annotations (roof, offset, height)
└── split/    training and validation lists
```

COSMO-SkyMed data © ASI.

### Miniset

A sample of CM3D in the same layout: 20 windows with 929 buildings.

Download: *coming soon* <!-- TODO: miniset link -->

## Code and full dataset

The code and the full CM3D dataset will be released after the paper is accepted.

## Citation

<!-- TODO: BibTeX -->

## License

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

The original WAM-DETR code is licensed under the
[Creative Commons Attribution-NonCommercial 4.0 International License](LICENSE).

For commercial use, please contact the authors to obtain
separate permission.
