# Data Sources and Licenses

The data tables in this repository describe Xinwu District, Wuxi, China. The [MIT License](../LICENSE) covers the code, the trained models and the result tables. It does not cover the data tables listed here, which keep the licenses of their sources.

| Files | Source | License |
| --- | --- | --- |
| 250 m grid tables: `Data/Processed/BuiltEnvironment/`, `Data/Processed/Indicators/`, `Data/Processed/Transportatio/`, `Data/Processed/Energy/xinwu_energy_250m.csv`, `Mapping/*_250m.csv` | Computed in this project on a grid within the OpenStreetMap district boundary, from OpenStreetMap roads, water and subway stations and the datasets [1]–[3] | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Model datasets: `Mapping/8x_3y/dataset.csv`, `Mapping/12x_3y/dataset.csv`, `Mapping/20x_3y/xgboost/dataset.csv`, `Robust/data/` | Computed from the 250 m grid tables | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Energy use of each building: `Data/Processed/Energy/xinwu_building_energy_FINAL.csv`, `Data/Processed/Energy/xinwu_building_energy_sample.csv` | EnergyPlus simulations of this project for the buildings of 3D-GloBFP [2], with land use from EULUC-China 2.0 [1] | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

## Attribution

If you use these data, please credit the sources:

- OpenStreetMap data: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright.
- [1] Z. Li and B. Chen, "EULUC China 2.0: Essential Urban Land Use Categories Map across China for 2022," Zenodo, 2025. https://doi.org/10.5281/zenodo.15180905
- [2] Y. Che et al., "Building height of Asia in 3D-GloBFP," Zenodo, 2024. https://doi.org/10.5281/zenodo.12674244
- [3] S. G. Wang, J. Y. He, R. Ma, Z. Y. Cheng, and H. Ding, "A Comprehensive Vector Dataset of Bus Networks Across China for the Year 2024," figshare, 2025. https://doi.org/10.6084/m9.figshare.28323971

The source layers themselves are not included in this repository. `scripts/preprocess_xinwu.py` lists the files it expects.
