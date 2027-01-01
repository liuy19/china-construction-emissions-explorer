# China construction emissions explorer

Interactive data explorer for the paper:

> Yuan Liu, Weiguang Cai, Mingming Hu, Yasushi Kondo, Nan Zhou, Hanlong Liu, Edgar Hertwich, & Ranran Wang.
> Declining construction emissions in China mask a shrinking mitigation window. *Nature Climate Change* (2027).
> https://doi.org/10.1038/s41558-026-02831-6

The explorer shows floor area, construction materials and CO₂ emissions of building construction in China by
building type, structure, material, scenario and start year of mitigation. It is available in English and Chinese. Floor area and materials cover 1980 to
2100, and emissions cover 2025 to 2100.

## Files

| File | Content |
|---|---|
| `index.html` | The explorer. It needs no build step and no external library. |
| `cube-ssp1.json`, `cube-ssp2.json` | Results every five years from 2025 to 2100, and cumulative values, for 73 scenarios per pathway |
| `annual/` | Annual results by scenario, and the historical series from 1980. Scenarios with one measure delayed are in the cube files only |
| `fonts/` | Inter, Source Serif 4, and subsets of Noto Sans SC and Noto Serif SC for the Chinese text |

To run the explorer on your own computer, start a local server in this folder (`python -m http.server`) and open
http://localhost:8000.

## Model code and data

The model code, input data and results of the paper are archived on Zenodo:

> Liu, Y., Cai, W., Hu, M., Kondo, Y., Zhou, N., Liu, H., Hertwich, E., & Wang, R. (2026). Code and data for "Declining construction emissions in China mask a shrinking mitigation window" (Version v1) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.23807125


“By mitigation measure” shows each measure applied on its own. These scenarios were computed with the same model for
this explorer and are not part of the Zenodo record. In “By start year”, delaying one measure reproduces the data of
Fig. 3c and Supplementary Fig. 7.

## Licence

Code: MIT (see `LICENSE`). Data: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The typefaces are
distributed under the SIL Open Font License (see the licence files in `fonts/`).
