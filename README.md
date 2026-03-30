# diff-surfel-rasterizations

This repository contains differentiable 2D Gaussian surfel rasterization kernels used in [GLINT](https://youngju-na.github.io/GLINT).

## Origins & Credits

This code is originally from [xbillowy/diff-surfel-rasterizations](https://github.com/xbillowy/diff-surfel-rasterizations), which was developed for [**EnvGS: Modeling View-Dependent Appearance with Environment Gaussian**](https://github.com/zju3dv/EnvGS).

We have modified the rasterization kernels to support GLINT's transparency and transmission rendering pipeline.

## Contents

- `diff-surfel-rasterization/` — Original 2DGS rasterization engine, from [hbb1/diff-surfel-rasterization](https://github.com/hbb1/diff-surfel-rasterization)
- `diff-surfel-rasterization-wet/` — EnvGS-style wet rasterization (modified for GLINT)
- `diff-surfel-rasterization-wet-ch06/` — Wet rasterization with 6-channel output (modified for GLINT)
- `diff-surfel-rasterization-wet-ch08/` — Wet rasterization with 8-channel output (modified for GLINT)

## Installation

```bash
pip install \
  diff-surfel-rasterization-wet \
  diff-surfel-rasterization-wet-ch06 \
  diff-surfel-rasterization-wet-ch08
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
