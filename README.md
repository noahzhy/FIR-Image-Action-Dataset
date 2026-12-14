# FIR Image Action Dataset

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

> **License**: This dataset is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) license. See [`LICENSE`](LICENSE) for the full Legal Code.

## Sensors

* Melexis *MLX90640-BAA* (short for mlx90640)
* Heimann *HTPA 32x32d L2.1* (short for htpa32)
* Raspberry Pi *Camera Module v2* (short for camerav2)

## Condition

| Description/Sensors      | mlx90640                  | htpa32-01                  | htpa32-02                  | camerav2                        |
| ------------------------ | ------------------------- | -------------------------- | -------------------------- | ------------------------------- |
| Sensor model             | Melexis *MLX90640-BAA*    | Heimann *HTPA 32x32d L2.1* | Heimann *HTPA 32x32d L2.1* | Raspberry Pi *Camera Module v2* |
| Resolution of the sensor | 32 × 24 pixels            | 32 × 32 pixels             | 32 × 32 pixels             | 320 × 240 pixels                |
| Sensor position          | Mid-center of the ceiling | Mid-center of the ceiling  | Corner of the ceiling      | Mid-center of the ceiling       |
| Sensor height            | 2355 mm                 |                            |                            |                                 |
| Sensor FOV               | 110° × 75°                | 90° × 90°                  | 90° × 90°                  | 62.2° × 48.8°                   |
| Viewing Direction        | Vertically downward       | Vertically downward        |                            | Vertically downward             |
| Frame rate               | 8 fps                     |                            |                            | 24fps                           |

## Dataset

### Environment

* At most one person in the room
* To get closer to the real environment, there is at least one heat source in the room.
* Two or three persons are acting in a sequence (No frames contain more than two persons at the same time.)

### Indoor scenes

### Actions

* "sit"
* "stand"
* "walk"
* "fall"
* "lie"
* "standup"
* "sitdown"
* "lying"

### Dataset file format

The data file name format as following:

`<date>_<sensor model>_<indoor scene>_<lighting>_<heat source>.csv`

E.g., 20200623_mlx90640_01_natural_none.csv

#### Sensor model

It's correspond to the sensors in the "Condition" part above, such as "mlx90640", "htpa32-01", "camerav2".

#### Lighting

* "light" means that data is collected when fluorescent lamp is turned on.
* "dark" means that data is collected at night without any light source.
* "natural" means that data is collected with natural lighting.

#### Heat source

There are five type of heat source.

* "none": no any heat source.

## Citations
```
@misc{zhang2020fir,
  title={FIR-Image-Action-Dataset},
  author={Zhang, H},
  year={2020},
  publisher={Rep{\'e}r{\'e} {\`a} https://github. com/visiongo-kr/FIR-Image-Action-Dataset\# fir-image~…}
}
```

## Ethics, De-identification & Takedown Policy

- **Independent Research & IRB Disclosure**: *"This work was conducted independently without institutional affiliation; therefore, formal institutional IRB review was not accessible."* All data collection strictly adhered to the Declaration of Helsinki and minimal-risk human-subjects research principles.
- **Informed Consent & Minimal-Risk Adult Participation**: All recordings capture non-invasive indoor daily activities and cushioned simulated falls (`Minimal Risk`) performed voluntarily without compensation by consenting adult volunteers (no minors or vulnerable populations). Every participant signed a written informed consent form prior to recording; the blank template is provided in [`INFORMED_CONSENT_TEMPLATE.md`](INFORMED_CONSENT_TEMPLATE.md).
- **Technical De-identification**: The $24\times32$ thermal array natively captures no facial features or audio/voiceprints. The de-identified benchmark release package strips synchronized RGB videos, facial imagery, voiceprints/audio, raw wall-clock timestamps, device identifiers, and other quasi-identifiers so released thermal matrices cannot be reverse-engineered to identify any individual.
- **Takedown Policy**: Any participant may contact the repository maintainers at any time to request **permanent deletion** of all recordings and derived samples corresponding to their participation.

## License

This dataset is released under the [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) license. The complete official Legal Code is provided in [`LICENSE`](LICENSE).



