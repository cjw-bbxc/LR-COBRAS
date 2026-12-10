# Logical Reasoning-Enhanced Interactive Clustering: An Efficient Algorithm for Large-Scale Datasets

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)

## Table of Contents

- [Citation](#citation)
- [Background](#background)
- [Install](#install)
- [Datasets](#datasets)
- [Usage](#usage)
- [Related Efforts](#related-efforts)
- [Contact](#contact)
- [License](#license)

## Citation

If you use LR-COBRAS in your research, please cite our paper:

```bibtex
@article{zhou2025logical,
  title     = {Logical reasoning-enhanced interactive clustering: an efficient algorithm for large-scale datasets},
  author    = {Zhou, Ning and Cao, Jiawei},
  journal   = {The Visual Computer},
  volume    = {41},
  number    = {13},
  pages     = {10559--10576},
  year      = {2025},
  doi       = {10.1007/s00371-025-04054-w}
}
```
[![Paper][(https://img.shields.io/badge/Paper-DOI%3A10.1007%2Fs00371--025--04054--w-blue)](https://doi.org/10.1007/s00371-025-04054-w)](https://linkinghub.elsevier.com/retrieve/pii/S0895611125001326)

## Background

To address the challenges of high user involvement and low time efficiency in handling large datasets, we propose an
enhanced interactive clustering algorithm called LR-COBRAS, which integrates logical reasoning. By applying logical
rules, the algorithm autonomously infers new relationships between data points from user-provided constraints,
significantly reducing the need for user interaction. Furthermore, LR-COBRAS introduces a dynamic super-instance
refinement process and custom data structures to adaptively adjust clustering granularity, enhancing flexibility,
accuracy, and overall time efficiency. Extensive experiments on benchmarks such as CIFAR100, ImageNet, and UCI datasets
demonstrate that LR-COBRAS not only reduces user interaction but also significantly improves query efficiency and time
efficiency while maintaining high clustering quality. This work presents a novel approach that leverages logical
reasoning to optimize interactive clustering, particularly for complex and large-scale datasets.The source code for our
implementation is available on https://github.com/cjw-bbxc/LR-COBRAS.

## Install

We are using Python 3, and for specific environment configuration, please refer to `environment.yml`. Additionally, for
using Prolog, we are utilizing SWI-Prolog. Due to version differences, please follow the guidance on the official
website for downloading and installation.

## Datasets

Caltech 256: https://www.kaggle.com/datasets/jessicali9530/caltech256

CIFAR100: https://www.kaggle.com/datasets/melikechan/cifar100/data

ImageNet: https://www.kaggle.com/datasets/lijiyu/imagenet

## Usage

After installing and configuring all environments, please use the following command to run the program example

```shell
cobras_ts --visual --images datasets/test-cufar
```

## Related Efforts

Original COBRAS code: https://github.com/ML-KULeuven/cobras

## Contact

If you have any questions, feel free to raise an issue or contact me at my email: lkx.bbxc@gmail.com.

## License

[MIT](LICENSE)
