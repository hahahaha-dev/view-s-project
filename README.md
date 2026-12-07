# Sweet Atlas · 甜味地理

直接用浏览器打开根目录的 `index.html` 即可离线演示。网页源码和静态资源在 `dist/`，开发入口为 `dist/index.html`。第一、二章在支持 WebGL 的浏览器中提供三维封面、镜头推进和地球仪，也可切换二维模式。

## 五章内容

- 序章恢复「可旋转星云版」的历史底图、浮雕标题、树桩蛋糕档案与原地旋转的黄铜地球仪。点击进入时由镜头推进再交接至第二章，空白区域的鼠标移动不驱动相机。
- 环球展厅以大西洋为默认视角，地球仪缓慢自转，可暂停、拖动、缩放、切换昼夜，也可搜索城市和国家飞行定位。二维地图可平移、缩放和点击国家。风味筛选为匹配国家填色，点开某国仍能查看其他国家的同风味分布。操作方式参考 [芝麻园地地球仪](https://zhimayuandi.com/tutorial/earth-globe/) 和 [Meowv 三维地球仪](https://meowv.com/tools/3d-globe/)。
- 数据专题以四条开放的统计带围绕世界地图，右侧为大洲构成和国家排行，下方为风味热力矩阵、甜度与难度散点图、甜度分布。支持切换内轨指标、点击甜品下钻、双区域对照、图表放大和减少动效。其他专题包含桑基图、原料共现、雨云图、PCA 和聚类画像。热量、评分与人气缺少可比记录的视图按缺项展示。散点框选与其他章节共享筛选状态。
- 甜品星云用 65 款甜品的风味标签计算 Jaccard 相似度。三维力导向布局包含相似度引力、节点斥力、碰撞约束和星团中心引力。鼠标拖拽可旋转全景，滚轮缩放，也可开启或暂停自动旋转。节点位置在筛选时保持稳定，选中甜品后展开独立档案与相近甜品。
- 宿舍手册的索引可按冰箱、微波炉、明火、难度和风味筛选，也可跳转到本页食谱。各份档案标明工具、动手时间和静置时间，可展开食材清单与制作步骤。

## 主要文件

| 文件 | 职责 |
| --- | --- |
| `index.html`、`atlas.css`、`spatial.css`、`immersive.css` | 章节布局、二维视图和沉浸式界面 |
| `atlas.js`、`spatial-ui.js`、`immersive-ui.js` | 共享筛选、档案、抽屉、对比、过渡和二维降级入口 |
| `spatial-engine.js` | 共用 WebGL 渲染器、相机、射线拾取、画质和场景释放 |
| `immersive-cover.js`、`title-outlines.js`、`dist/art/campaign-*` | 历史封面、立体标题及镜头推进 |
| `immersive-globe.js`、`geographic-polish.css` | 全屏球体、二维地图与同风味变色 |
| `radial-analysis.js`、`silk-surfaces.js`、`radial-analysis.css`、`radial-charts.js`、`atlas-research.js` | 四轨曲面地图、分析专题、统计图形和下钻联动 |
| `nebula-space.js`、`nebula.js`、`nebula.css` | 三维力导向、透视投影、旋转、筛选和甜品档案 |
| `editorial-collections.js`、`editorial-collections.css` | 双甜品对比、甜品档案与宿舍手册 |
| `spatial-scenes.js`、`spatial-data-scenes.js` | 场景组件与共现网络 |
| `models-3d.js` | 甜品参数化网格、PBR 材质、近远景细节 |
| `geo-3d.js`、`globe-3d.js`、`map-data.js` | 经纬度、球面纹理、展开地图与样本弧线 |
| `data.js`、`expanded-data.js`、`DATA-SOURCES.md` | 数据、来源和评分口径 |

## 来源与适用范围

- Three.js 0.160.1 由官方 npm 包固定版本分发，MIT 许可证随代码打包。没有外部三维资源请求。
- 地图采用 [Natural Earth 1:110m Admin 0 Countries](https://www.naturalearthdata.com/downloads/110m-cultural-vectors/110m-admin-0-countries/) v5.1.2 公共领域地理数据。地图精度受底图比例尺限制。
- 甜品模型为本项目制作的程序化模型。星云使用项目插画和渲染图。还原的封面资产沿用旧版原图，资产说明见 `COVER-ART.md`。
- 数字地球的陆地轮廓、地理定位和国界来自 Natural Earth。地貌纹理、海洋分层与薄云为程序绘制。
- 中文浮雕字以 Noto Serif SC 轮廓制作，字形授权见随源代码保留的 SIL Open Font 1.1 许可证。
- 65 条策展记录覆盖 24 个国家、6 个大洲与 53 个风味标签。16 条为宿舍参考做法。数量、比例与共现描述本样本。弧线表示样本中共享风味的关系。
