Welcome to the AgReFed Drought Status notebooks pages.

Drought Status notebooks were developed to work with the Australian Drought Monitor dataset generated under UniSQ [Northern Australian Climate Program (NACP)](https://www.nacp.org.au/drought_monitor) and its potential applications. We developed two notebooks
* [Read and analyse the drought indices](https://github.com/AgReFed/drought-status-notebooks/wiki/Drought-status-workshop#notebook-1-composite-drought-indices)
* [Economic value of drought monitor information](https://github.com/AgReFed/drought-status-notebooks/wiki/Drought-status-workshop#notebook-2-drought-assistance)

Going through these notebooks in the 




* **Compatibility:** We need to install the netCDF4 package to work with the dataset.
* **Products used:** [UniSQ Drought Monitor Data](https://eprints.usq.edu.au/48151/) were stored in netcdf files. Each netcdf file stores data for each monitoring timescale ranging in 1, 3, 6, 9, 12 ,24, 36 months.

## Background

Drought is one of the most severe natural disasters Australia faces, inflicting serious impacts on the agricultural industry. An Australia-wide drought monitor was developed to provide detailed and timely data regarding drought conditions that will aid producers and policy makers alike. The Australian Drought Monitor applies the benefits of multi-index drought monitoring techniques to the whole of Australia, combining the most drought-relevant data into a single idex called Combined Drought Index (CDI) for each time scale from 1 month to 36 months. We are interested in how the Combined Drought Indices can represent the realisitc drought conditions at locations, supporting farm managers in their management decisions and policy makers in drought relief policies.

## Description

This notebook demonstrates how to access and analyse the data, data plotting and mapping. The drought conditions were categorised based on percentile rank values of the Austalian Combined Drought Indicator (CDI), given in below table

| Value | Category|
| --- | --- | 
| < 0.02 | Exceptional Drought |
| 0.02-0.05 | Extreme Drought |
| 0.05-0.1 | Severe Drought |
| 0.1-0.2 | Moderate Drought |
| 0.2-0.3 | Slightly Dry |
| 0.3-0.7 | Near Normal |
| 0.7-0.8 | Slightly Wet |
| 0.8-0.9 | Moderate Wet |
| 0.9-0.95 |Severe Wet |
| 0.95-0.98 | Extreme Wet |
| > 0.98 | Exceptional Wet |

```python
import netCDF4
```