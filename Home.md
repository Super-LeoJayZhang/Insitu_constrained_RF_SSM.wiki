Welcome to the Insitu_constrained_RF_SSM wiki!

Author: Lijie Zhang (ITC, University of Twente)

_The original idea is from Yijian Zeng (ITC) to examine the relationship between the properly selected predictors and surface soil moisture by random forest model. Ruodan Zhuang (University of Basilicata) helps with the data processing._
_The authors gratefully acknowledge the computing time granted on the Linux Server at the Water Department of ITC, the Netherlands._
This repo is supposed to fulfill the following scientific needs:

1. Obtaining the in-situ surface soil moisture from International Soil Moisture Network (ISMN), data is available on the official website: [https://ismn.geo.tuwien.ac.at/en/](https://ismn.geo.tuwien.ac.at/en/), the core package in this part of work: [https://pypi.org/project/ismn/](https://pypi.org/project/ismn/).

2. Downloading the land surface features from [Google Earth Engine (GEE)](http://code.earthengine.google.com/), including: 
> Land surface temperature [MOD11A1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_006_MOD11A1)

> NDVI and EVI [MOD13A1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_006_MOD13A1)

> Precipitation [ECMWF/ERA5](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_DAILY)

And synchronizing the land surface (/atmosphere) features with the in-situ SSM in spatial- and temporal- resolution (daily, 1km).

3. Training and testing the Random Forest Model with 70% of the data, and validating and evaluating with the rest 30%.

4. Applying the Trained RF model on the gridded land surface features to get the long-term in-situ contained global surface soil moisture.


The produced data is available on: Zhang, Lijie; Zeng, Y. (Yijian); Zhuang, Ruodan (2021): RF_global_SSM_2000-2019_0.25degree_V1. figshare. Dataset. https://doi.org/10.6084/m9.figshare.14932884.v1 