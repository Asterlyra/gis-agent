# GIS Agent

面向城市空间分析的本地工作台，使用 PyQGIS 完成空间计算，支持邻近、覆盖与多条件未覆盖分析。离线模式执行固定流程；在线模式调用模型服务。


![GIS Agent 工作台显示武汉江汉区的学校与公交邻近分析、计划轨迹和成果](docs/images/workbench.png)

*截图来自公开示例数据上的江汉区离线运行。底图 © OpenStreetMap contributors。*

## 可以分析什么

- **学校与公交邻近**。按设定的直线距离筛选公交站点服务范围内的学校，学校面使用内部代表点。
- **公园并集覆盖**。合并公园图层中的重叠面积后计算覆盖，避免重复计数。
- **多条件未覆盖用地**。按公交与医院各自的距离阈值生成服务范围，求并集后从居住用地中扣除，统计两类服务都未覆盖的部分。

分析工作台把研究区、图层、距离阈值和 Agent 策略放在同一页面。执行器使用 PyQGIS 计算空间结果并在地图上显示，右侧保留计划、执行轨迹和空间检查，成果可下载。离线模式使用固定流程核验计算链，在线模式可比较逐步工具调用、结构化计划及附带空间检查的结构化计划。

## 本地运行

需要 QGIS/PyQGIS 和 Python 3.11。通过 `./setup.sh` 创建 Conda 环境，或将 `GIS_PYTHON` 指向已配置的 QGIS Python，运行 `./run_v2.sh serve --port 8766`，打开 http://127.0.0.1:8766。在线模式使用 `.env.local` 中的服务凭据，参见 `.env.example`。请勿提交密钥和运行记录。

示例数据来自 OpenStreetMap/Geofabrik，© OpenStreetMap contributors，以 ODbL 1.0 提供，详见 `v2/data/数据来源与许可.md` 和 `v2/data/provenance.json`。地图组件 Leaflet 的许可见 `v2/static/vendor/LEAFLET-LICENSE`。数据不能代表权威行政边界或设施完整状况。

QGIS 原生环境及实验结果需要单独验证；现有测试可以用配置了 PyQGIS 的 Python 执行 `python -m pytest`。

## 许可

本项目原创代码采用 [MIT License](LICENSE)。第三方代码、数据和素材各自适用其原有许可。
