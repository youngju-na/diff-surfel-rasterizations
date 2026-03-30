# diff-surfel-rasterizations

This repository contains differentiable 2D Gaussian surfel rasterization kernels used in [GLINT: Modeling Scene-Scale Transparency via Gaussian Radiance Transport](https://youngju-na.github.io/GLINT) (CVPR 2026).

This code is forked from [xbillowy/diff-surfel-rasterizations](https://github.com/xbillowy/diff-surfel-rasterizations), originally developed for [**EnvGS: Modeling View-Dependent Appearance with Environment Gaussian**](https://github.com/zju3dv/EnvGS).

## Contents

| Directory | Status | Description |
|-----------|--------|-------------|
| `diff-surfel-rasterization/` | Unmodified | Original 2DGS rasterizer from [hbb1/diff-surfel-rasterization](https://github.com/hbb1/diff-surfel-rasterization) |
| `diff-surfel-rasterization-wet/` | Unmodified | EnvGS wet rasterization from [xbillowy/diff-surfel-rasterizations](https://github.com/xbillowy/diff-surfel-rasterizations) |
| `diff-surfel-rasterization-wet-ch06/` | **Modified for GLINT** | 6-channel wet rasterization |
| `diff-surfel-rasterization-wet-ch08/` | **Modified for GLINT** | 8-channel wet rasterization |

## Installation

```bash
pip install \
  submodules/diff-surfel-rasterizations/diff-surfel-rasterization-wet \
  submodules/diff-surfel-rasterizations/diff-surfel-rasterization-wet-ch06 \
  submodules/diff-surfel-rasterizations/diff-surfel-rasterization-wet-ch08
```

## Citation

If you use this code, please cite the original EnvGS paper:

```bibtex
@article{xie2024envgs,
  title={EnvGS: Modeling View-Dependent Appearance with Environment Gaussian},
  author={Xie, Tao and Chen, Xi and Xu, Zhen and Xie, Yiman and Jin, Yudong and Shen, Yujun and Peng, Sida and Bao, Hujun and Zhou, Xiaowei},
  journal={arXiv preprint arXiv:2412.15215},
  year={2024}
}
```

And the original 2DGS paper:

```bibtex
@inproceedings{Huang2DGS2024,
  title={2D Gaussian Splatting for Geometrically Accurate Radiance Fields},
  author={Huang, Binbin and Yu, Zehao and Chen, Anpei and Geiger, Andreas and Gao, Shenghua},
  booktitle={SIGGRAPH 2024 Conference Papers},
  year={2024},
  doi={10.1145/3641519.3657428}
}
```