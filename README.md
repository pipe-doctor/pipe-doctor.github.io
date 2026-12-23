# Pipe Doctor

把供水管网 GIS 数据修复成 EPANET 水力模型，并分析压力、爆管影响、消防流量、水龄和改造方案。
Repairs water network GIS data into EPANET hydraulic models and analyses pressure, bursts, fire flow, water age and upgrades.

- 产品介绍 / About: https://pipe-doctor.github.io/ , https://pipe-doctor.github.io/en/
- 软件 / App: https://pipe-doctor.github.io/app/
- 使用说明书 / User guide: [中文](https://pipe-doctor.github.io/manual.html), [English](https://pipe-doctor.github.io/manual-en.html)

想试用自己的管网或提出建议，请在 [Issues](https://github.com/pipe-doctor/pipe-doctor.github.io/issues) 留言，不要上传管网数据。
Questions and requests are welcome in Issues. Please do not upload network data.

模型未经实测校核时，结果只适合初步分析，不能直接用于设计或调度决策。
Without calibration against measurements, results only suit preliminary analysis.

## 数据与软件来源 / Sources

- Turangi 供水管线：[Taupō District Council](https://www.arcgis.com/home/item.html?id=0845aaa0661e49fe9f126ed63505b111)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，有改动。水库水头和用水量为假设值，结果不代表当地实际供水情况。
- Turangi 航拍（`tiles/`）：[LINZ Data Service](https://data.linz.govt.nz/)，Waikato 0.2m Rural Aerial Photos (2025-2026) 草稿版，CoLAB 授权，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，已缩放并切片。
- 高程：Copernicus DEM GLO-90。
- Net3：EPANET 官方示例管网（美国环境保护署）。
- 底图：OpenFreeMap、OpenMapTiles、OpenStreetMap；卫星图为 [Sentinel-2 cloudless](https://s2maps.eu) 2016，EOX，CC BY 4.0。
- 第三方软件许可见 `THIRD_PARTY_LICENSES.txt`。
