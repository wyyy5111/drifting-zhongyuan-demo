# 第三方开源软件、地图与开放数据声明

《漂流的中原》使用下列开源软件与开放数据。此清单用于说明主要依赖及其上游许可，不替代各上游项目随版本发布的完整许可证文本。依赖的精确版本以 `package-lock.json` 与 `requirements.txt` 为准。

## 前端与工程依赖

| 项目 | 主要用途 | 上游许可 |
| --- | --- | --- |
| React、React DOM、React Router | Web 界面与路由 | MIT |
| Apache ECharts | 数据图表 | Apache License 2.0 |
| Lucide | 界面图标 | ISC |
| Vite | 前端构建 | MIT |
| TypeScript | 类型检查与编译 | Apache License 2.0 |
| Vitest、Testing Library、jsdom | 前端自动化测试 | MIT |
| Playwright | 端到端浏览器测试 | Apache License 2.0 |

## 后端与数据处理依赖

| 项目 | 主要用途 | 上游许可 |
| --- | --- | --- |
| FastAPI、Pydantic | API 与数据校验 | MIT |
| Starlette、Uvicorn | ASGI Web 服务 | BSD 3-Clause |
| pandas | 表格数据处理 | BSD 3-Clause |
| Apache Arrow / pyarrow | Parquet 数据导出 | Apache License 2.0 |
| Pillow | 截图缩略图与联系表生成 | HPND |
| Requests | HTTP 客户端 | Apache License 2.0 |
| HTTPX2 | API 测试客户端 | BSD 3-Clause |
| PyYAML | 配置读取 | MIT |
| Beautiful Soup | 开放页面解析 | MIT |
| pytest | Python 自动化测试 | MIT |

## 地图底图数据

离线世界陆地图形由 Natural Earth `ne_110m_land` 数据生成。Natural Earth 数据属于公共领域：<https://www.naturalearthdata.com/about/terms-of-use/>。

若数据处理脚本查询 OpenStreetMap/Overpass，OpenStreetMap 数据适用 Open Data Commons Open Database License（ODbL）：<https://www.openstreetmap.org/copyright>。作品不得据此改变 OpenStreetMap 的署名与许可要求。

## 博物馆与知识数据

作品归集 The Metropolitan Museum of Art、Smithsonian Open Access、Art Institute of Chicago、Wikidata 等来源的开放元数据。各条文物记录保留来源机构、原始记录链接、抓取时间及权利字段。

开放元数据许可不自动等于每张文物图片均可再分发。图片能否在离线包中保存，必须以原始记录的图片权利声明为准；版权不明、受限或不可再分发的图片只保留文字占位与原始来源链接。Wikidata 结构化数据依据 CC0 发布；Wikimedia Commons 图片仍以各文件页许可为准。

## 作品自身许可

项目自身代码与文档的授权见根目录 `LICENSE`。第三方商标、馆藏记录、图片及数据不因被本项目引用而转为项目自身版权。
