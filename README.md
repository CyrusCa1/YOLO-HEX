# YOLO-HEX: Identifying the Infrared Hosts of Radio Galaxies and Measuring Their Extent Anywhere in Survey Images

**Yongren Cai, Yuhe Deng and Xiangru Li** (corresponding author, lixiangru@m.scnu.edu.cn)

School of Computer Science, South China Normal University, Guangzhou 510631, China

**Paper status:** Submitted to *Research in Astronomy and Astrophysics* (RAA).

```bibtex
@article{Cai_YOLO-HEX,
  title   = {{YOLO-HEX}: Identifying the Infrared Hosts of Radio Galaxies and Measuring Their Extent Anywhere in Survey Images},
  author  = {Cai, Yongren and Deng, Yuhe and Li, Xiangru},
  journal = {Research in Astronomy and Astrophysics},
  note    = {Submitted; full reference to be added after acceptance}
}
```

## Overview

New-generation radio surveys such as EMU will discover hundreds of thousands of extended radio galaxies, too many to catalogue by eye. Cataloguing requires each source's morphological class, infrared host galaxy, and largest angular size (LAS) and position angle (PA) of its radio emission; the host determines whether a redshift and a physical size can be assigned. However, existing models trained on RadioGalaxyNET, built from the ASKAP EMU Pilot Survey, describe sources with axis-aligned bounding boxes and do not measure the LAS or PA. We propose YOLO-HEX (YOLO for Host and EXtent), a coarse-to-fine two-stage network that gives each source's bounding box, morphological class, host position, LAS and PA in a single forward pass.

![YOLO-HEX framework](assets/framework.png)

## Release status

The code for data preprocessing, training and inference, the trained weights of the five seeds and the
training logs will be released in this repository after the paper is accepted.

## Dataset

The models are trained and evaluated on RadioGalaxyNET (Gupta et al. 2024, PASA, 41, e001), available at
<https://doi.org/10.25919/btk3-vx79>. This repository does not redistribute the dataset.

## Acknowledgements

YOLO-HEX is built on [Ultralytics YOLO11](https://github.com/ultralytics/ultralytics).

## License

This repository is released under the GNU Affero General Public License v3.0 (AGPL-3.0); see [LICENSE](LICENSE).
It builds on and extends modules of Ultralytics YOLO, which is distributed under the same license.
