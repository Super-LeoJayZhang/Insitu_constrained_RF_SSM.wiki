Welcome to the Insitu_constrained_RF_SSM wiki!

Author: Lijie Zhang (ITC, University of Twente)

_The original idea is from Yijian Zeng (ITC), and many thanks for the help from Ruodan Zhuang (University of Basilicata) during the data processing._
_Thanks Yijian again for providing the calculation resource on the server of the Water Department at ITC._

This repo is supposed to fulfill the following scientific needs:

1. Obtain the in-situ surface soil moisture from International Soil Moisture Network (ISMN), data is available on the official website: [https://ismn.geo.tuwien.ac.at/en/](https://ismn.geo.tuwien.ac.at/en/), the core package in this part of work: [https://pypi.org/project/ismn/](https://pypi.org/project/ismn/).

2. Download the land surface features from [Google Earth Engine (GEE)](http://code.earthengine.google.com/), including: 
> Land surface temperature [MOD11A1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_006_MOD11A1)

> NDVI and EVI [MOD13A1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_006_MOD13A1)

> Precipitation [ECMWF/ERA5](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_DAILY)

And synchronize the land surface (/atmosphere) features with the in-situ SSM in spatial- and temporal- resolution (daily, 1km).

3. Training and testing the Random Forest Model with 70% of the data, and validating and evaluation with the rest 30% of the data.

4. Apply the Trained RF model on the gridded land surface features to get the long-term in-situ contained global surface soil moisture.


 **The produced data will be available soon.**