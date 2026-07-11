# 第三方开源软件、地图与开放数据声明

《漂流的中原》公开静态演示分发压缩后的浏览器代码、203条真实开放馆藏数据快照和43张允许再分发的本地缩略图。浏览器运行时与构建工具的完整上游许可证正文和 NOTICE 保存在 `third_party_licenses/npm/`。

## 浏览器运行时

| 项目 | 版本 | 用途 | 上游许可 |
| --- | --- | --- | --- |
| React、React DOM | 18.3.1 | Web界面 | MIT |
| React Router、`@remix-run/router` | 6.30.4 / 1.23.3 | Hash路由 | MIT |
| Apache ECharts、zrender | 6.1.0 | 数据图表 | Apache-2.0 / BSD-3-Clause |
| Lucide React | 0.468.0 | 界面图标 | ISC |
| Scheduler、tslib、js-tokens、loose-envify | 随许可证索引列明 | 运行时支撑 | MIT / 0BSD |

Vite、TypeScript、Vitest、Playwright与测试工具的许可证正文也随目录保留，用于说明当前静态构建的生成与验证工具链；这些工程工具本身不作为浏览器运行时执行。

## 地图底图数据

离线世界陆地图形由 Natural Earth `ne_110m_land` 数据生成。Natural Earth 数据属于公共领域，项目保留“Made with Natural Earth”署名：<https://www.naturalearthdata.com/about/terms-of-use/>。

终版静态演示不请求OpenStreetMap标准瓦片，也不依赖Overpass实时响应。

## 馆藏元数据与图像

作品归集 The Metropolitan Museum of Art、Smithsonian Open Access 与 Art Institute of Chicago 的开放馆藏记录。每条记录保留来源机构、对象ID、原始链接、抓取时间和权利字段。

开放元数据许可不自动等于每张图像均可再分发。随站发布的43张本地缩略图只对应明确标记为公共领域且允许再分发的记录；4条受限图像不进入本地缩略图目录。具体使用条件始终以馆藏机构原始记录及最新政策为准。

## 作品自身许可

作品自身代码与文档授权见根目录 `LICENSE`。第三方商标、馆藏记录、图片和数据不因被本项目引用而转为作品自身版权。
