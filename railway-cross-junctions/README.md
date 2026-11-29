# 异星工厂十字铁路枢纽盘点

本目录对应 Veros25 的《异星工厂十字铁路枢纽盘点》成片。蓝图、出场顺序与视频采用的 V4 实测数据一致。

## 先下载这一份

**[30 张主讲蓝图书](featured_blueprint_book.txt)** —— 打开文件后选择 GitHub 的 Raw，复制完整字符串，在游戏中使用“导入字符串”。书内顺序与视频一致，包含 21 张双轨和 9 张四车道枢纽。

- [30 张主讲图逐图说明](#视频中的-30-张蓝图)：结构、实测分数、作者与来源、原版和实测版下载。
- [全部 263 个初筛候选](catalogue/README.md)：片末巡览全量清单，保留 29 项不可比状态。
- [48 项精测 CSV](results/precision_48.csv) / [完整 JSON](results/precision_48.json)。
- [263 项初测 CSV](results/screening_263.csv) / [完整 JSON](results/screening_263.json)。
- [测试方法](METHOD.md) · [来源汇总](SOURCES.md) · [权利与来源说明](NOTICE.md)。

如需一次下载全部资料，可在仓库主页选择 **Code → Download ZIP**，解压后打开本目录。

## 数据范围

| 内容 | 数量 | 含义 |
| --- | ---: | --- |
| 来源目录记录 | 308 | 保留未取得可靠载荷的来源，不把近亲变体都视为新思路 |
| 视频片末展示的候选 | 263 | 从可取得的载荷展开版本，另加典型环岛信号变体 |
| 具有可比初测成绩 | 234 | 两种工况、统一供给与原生审核门槛通过 |
| 保留状态、不可比 | 29 | 导入、接口、信号、方向可达等原因；不是零分 |
| 详细复测 | 48 | 分类入围 46 项，加典型环岛和标准苜蓿叶 2 项补测 |
| 视频逐张讲解 | 30 | 21 张双轨、9 张四车道；均有精测结果 |

双轨指每个方向一进一出，共四臂；四车道指每臂两进两出。两组是不同需求下的选项，成绩保留车道标签，未按车道数折算。

## 视频中的 30 张蓝图

| 出场顺序 | 蓝图 | 结构 | 车道 | 平均列/分 | 完整占地（格²） | E | 来源 / 作者 |
| --- | --- | --- | --- | ---: | ---: | ---: | --- |
| 01 | [J214V4 · 典型单环岛](featured/J214V4.md) | 环行与环岛 | 2 | 29.2 | 1009.1 | 0.918 | [来源](https://forums.factorio.com/viewtopic.php?t=46855#p269404) · 原图作者未查明；GPT-6 添加 4 个环内链式信号，轨道几何保持原样 |
| 02 | [J087 · 紧凑直接十字](featured/J087.md) | 直接十字 | 2 | 44.8 | 1307.0 | 1.240 | [来源](https://forums.factorio.com/viewtopic.php?p=675078#p675078) · Taso4784 |
| 03 | [J113 · 斜向编织结](featured/J113.md) | Celtic 编织结 | 2 | 42.7 | 1294.3 | 1.186 | [来源](https://github.com/Factorio-Resources/FactorioBlueprintsWarehouse/blob/master/FactorioBlueprintsWarehouse/%E6%A8%A1%E6%9D%BF_%E9%93%81%E8%B7%AF%E7%9B%B8%E5%85%B3/%E5%B7%A6%E8%A1%8C2%E8%BD%A8/%E4%BA%8C%E4%BA%A4%E4%BA%8CF.txt) · 原作者未查明 |
| 04 | [J057 · 分层编织结](featured/J057.md) | Celtic 编织结 | 2 | 80.8 | 11658.9 | 0.749 | [来源](https://factoriobin.com/post/klq464) · 原作者未查明 |
| 05 | [J294 · 缓冲双 T](featured/J294.md) | 串联双 T | 2 | 19.4 | 7611.5 | 0.222 | 原创 · GPT-6 生成 |
| 06 | [J130 · 双 T 缓冲群](featured/J130.md) | 串联双 T | 2 | 49.6 | 56020.8 | 0.210 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · farcast |
| 07 | [J306 · 换边双节点](featured/J306.md) | 双节点菱形 | 2 | 28.8 | 17417.8 | 0.218 | 原创 · GPT-6 生成 |
| 08 | [J031 · 提前左转立交](featured/J031.md) | 提前置换左转 | 2 | 75.2 | 16717.7 | 0.581 | [来源](https://github.com/Opinionated-Blueprints/10-Books-Full-of-Rails/blob/master/10_Books_Full_of_Rails.txt) · Bocian |
| 09 | [J302 · 紧凑外置掉头](featured/J302.md) | 外置掉头 | 2 | 21.3 | 15370.2 | 0.172 | 原创 · GPT-6 生成 |
| 10 | [J185 · 紧凑螺旋环](featured/J185.md) | 环行与环岛 | 2 | 37.0 | 898.6 | 1.234 | [来源](https://forums.factorio.com/viewtopic.php?f=194&t=46855&start=100#p287112) · gyro2death |
| 11 | [J002 · 标准苜蓿叶](featured/J002.md) | 苜蓿叶回环 | 2 | 40.0 | 9634.0 | 0.408 | [来源](https://steamcommunity.com/sharedfiles/filedetails/?id=3365575897) · FeiJian |
| 12 | [J048 · 反向苜蓿叶](featured/J048.md) | 苜蓿叶回环 | 2 | 60.8 | 3912.1 | 0.972 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · sparr |
| 13 | [J009 · 四折回环立交](featured/J009.md) | 苜蓿叶回环 | 2 | 78.1 | 4115.6 | 1.217 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · ella |
| 14 | [J135 · Flower 回环](featured/J135.md) | 环行与环岛 | 2 | 87.1 | 52889.2 | 0.379 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · Hovedgade |
| 15 | [J068 · 横向胶囊立交](featured/J068.md) | 回形针／胶囊 | 2 | 78.1 | 6063.2 | 1.002 | [来源](https://forums.factorio.com/viewtopic.php?p=686676#p686676) · Flecheck |
| 16 | [J125 · 压缩多单元交叉](featured/J125.md) | 多单元并行交叉 | 2 | 76.2 | 16717.7 | 0.589 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · Sopel |
| 17 | [J152 · 并行 Multicross Turbo](featured/J152.md) | 多单元并行交叉 | 2 | 88.9 | 62488.3 | 0.356 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · Avona |
| 18 | [J043 · 半定向混合立交](featured/J043.md) | 定向涡轮／风车 | 2 | 78.8 | 13391.5 | 0.681 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · Hans Joachim |
| 19 | [J032 · Cube 分配枢纽](featured/J032.md) | 立方体角部分流 | 2 | 57.8 | 8831.6 | 0.615 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · DaveMcW |
| 20 | [J148 · Mosaic MK2](featured/J148.md) | 定向涡轮／风车 | 2 | 83.6 | 48389.7 | 0.380 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · Hovedgade |
| 21 | [J292 · Veros25 涡轮·信号调整版](featured/J292.md) | 定向涡轮／风车 | 2 | 83.7 | 17417.8 | 0.634 | 原创 · UP主本人 Veros25（原设计）；GPT-6（信号调整） |
| 22 | [J259 · Doubleabout](featured/J259.md) | 环行与环岛 | 4 | 44.3 | 1598.1 | 1.108 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · 原作者未查明 |
| 23 | [J256 · 可扩展四车道环岛](featured/J256.md) | 环行与环岛 | 4 | 50.6 | 2301.8 | 1.054 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · Kano96 |
| 24 | [J272 · 紧凑四车道十字](featured/J272.md) | 直接十字 | 4 | 59.6 | 2497.7 | 1.193 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556421) · Avona / _CodeGreen |
| 25 | [J235 · 紧凑四向回环](featured/J235.md) | 苜蓿叶回环 | 4 | 107.7 | 11195.0 | 1.018 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · Robert3D |
| 26 | [J242 · Star Loop](featured/J242.md) | 待核 / 混合机制 | 4 | 126.8 | 36922.8 | 0.660 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · akulen |
| 27 | [J240 · Spaghetti 双节点](featured/J240.md) | 串联双 T | 4 | 155.5 | 17513.1 | 1.175 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · Hovedgade |
| 28 | [J233 · Celtic Turbine 衍生](featured/J233.md) | Celtic 编织结 | 4 | 169.4 | 16423.2 | 1.322 | [来源](https://forums.factorio.com/viewtopic.php?p=684054#p684054) · MyaSSSko |
| 29 | [J241 · Spaghetti Knot](featured/J241.md) | 苜蓿叶回环 | 4 | 169.3 | 25649.0 | 1.057 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · Hovedgade |
| 30 | [J237 · Multicross Ramped](featured/J237.md) | 多单元并行交叉 | 4 | 181.8 | 76260.5 | 0.658 | [来源](https://forums.factorio.com/viewtopic.php?t=100614#p556416) · Teknolyth |

## 如何看分数

空间通行效率 `E = ((均衡车流 + 直行为主) / 2) / √完整占地`。吞吐量单位是列/分钟，占地单位是格²，因此 E 的量纲是列/(分钟·格)。它用于观察吞吐与占地的取舍，不能单独表示所有工厂中的最优解。

完整占地以蓝图内全部原有实体的轴对齐包围盒为准，包含原有引道，排除测试新增引道和接轨适配。原图装饰、接口长短也会影响这一口径。原版与实测版均保存，旧轨迁移和明确的信号适配单独说明。

本轮使用 Factorio 2.1.25 原生运行、1 台机车 + 4 节空载货运车厢、普通品质、核燃料和 7 级制动科技。涉及高架铁路的蓝图需要相应游戏内容。已验证 30 页主讲蓝图书在这套测试环境中完整导入和建造；不把这个结果外推为所有旧版本都兼容。

## 文件结构

- `featured_blueprint_book.txt`：30 页主讲实测蓝图书。
- `featured/`：逐图说明，按 ID 对照视频。
- `blueprints/original/`：263 个候选的归档原串。
- `blueprints/tested/`：235 个已保存的受测或审核载荷；须结合可比状态使用。
- `blueprints/parent_sources/`：J214V4 信号变体对应的未修改父版本。
- `catalogue/`：263 候选索引、详细来源和 308 条来源总目录。
- `results/`：初测、精测、方法和不可比原因。
- `manifest.json`：文件校验信息及蓝图可解码检查。

有限堵塞恢复试验中，48 项里 43 项在期限内清空，5 项截止仍有余车但继续通行；后者不标为死锁。任意外部铁路网的安全仍取决于区段划分、出口容车长度与回堵条件。
