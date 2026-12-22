# DESIGN.md — 开题工作进展汇报

## 一、全局视觉约定

### ① 画布与安全区

- 画布 1280×720；左右安全边距 40px（内容宽 1200px）
- 四区纵向区间：
  - A 页眉：y 0–6 主色顶条（出血）；y 24–64 页眉行（章节名 / 汇报名）
  - B 标题块：y 76–124 主标题（34px Bold 主色）；y 136 处 1px 贯通细线（#D6DCE5）
  - C 内容区：y 152–650（可用高 498px，必须铺满 1200px 宽）
  - D 页脚：y 660–700，左侧单位占位 14px 灰，右侧页码 14px 主色
- 封面 / 目录 / 章节扉页 / 结束页可省略 A/D，但不得出现页码

### ② 配色方案（学术蓝，全篇锁定）

| 槽位 | 取值 | 用途 |
| --- | --- | --- |
| 主色 | `#1E4FA8` | 顶条、编号、标题、结论条底 |
| 深色 | `#0E3F8C` | 深色块、章节扉页、重点 |
| 中色 | `#3D7BD9` | 描边、图表第二色、连接箭头 |
| 浅色 | `#E8EFF8` / `#F0F5FC` | 卡片底、表头浅底 |
| 强调色 | `#D9534F` | 差异标记、缺口、风险（单页 ≤3%） |
| 数据黄 | `#FFC107` | 核心数字高亮（单页 ≤3%） |
| 底色 | `#FFFFFF` / `#F7F9FC` | 主背景 |
| 正文色 | `#1A2230` / `#4A5568` / `#8B97A8` | 主 / 副 / 辅助 |
| 线框 | `#D6DCE5` / `#E5E7EB` | 描边、表格线 |

配色比：主色族 35–55%，白底 30–55%，浅色 0–35%，强调色 + 数据黄 ≤5%，金色 = 0。

### ③ 字体系统

- 中文字体：思源黑体（Source Han Sans）；西文/数字：Arial
- 字号阶梯：封面主标 60 / 章节大数字 180 / 巨型数据 88 / 页面主标 34 / 卡片小标 24–26 / 正文 22 / 表格 19–20 / 注解页脚 14

### ④ 视觉母题

全篇唯一贯穿结构元素：**主标题下的 1px 贯通细线**（y=136，通栏 1200px，#D6DCE5）。
只落主标题一处，不下放到任何卡片或小标题；卡内一律用留白和字重分层。

### ⑤ 配图清单（跨页全局）

全篇 L1 视觉统一为「学术蓝白等距技术插画」一类，生成方式全部为 ImageGen，风格词统一（flat isometric technical illustration, navy #1E4FA8 + white + #E8EFF8, no text）。

| 文件 | 用途 | 生成方式 | 真实内容 | 使用页 |
| --- | --- | --- | --- | --- |
| `assets/cover_barn.png` | 封面主角 | ImageGen | 俯视牛舍，十余头牛各带蓝色检测框，左侧大片留白 | P1 |
| `assets/portal_ui.png` | 门户界面示意 | ImageGen | 浏览器窗口内牛只图像缩略图网格 + 右侧详情面板 + 下载按钮 | P4 |
| `assets/arch_stack.png` | 架构示意 | ImageGen | 网关方块在前、两组服务块居中、向量网格数据库圆柱与缓存圆柱在后 | P5 |
| `assets/preprocess.png` | 预处理示意 | ImageGen | 左侧一张原图经箭头扇出到右侧多个变换结果帧 | P6 |
| `assets/curation.png` | 筛查整理示意 | ImageGen | 散落数据卡经筛板落入下方整齐分类堆叠，旁有放大镜核验 | P9 |
| `assets/lodo_test.png` | 留一域测试示意 | ImageGen | 三个数据源块汇入中心检测器，第四个块以虚线连到结果仪表 | P12 |

全部 6 张已逐张核对：无文字/水印、主体与页面语义一致、比例可适配对应位置、风格同一套。

---

## 二、逐页设计

### P1 封面

| 字段 | 内容 |
| --- | --- |
| title | 牛只计算机视觉数据资源与跨域检测研究 |
| type | cover |
| role | hero |
| rhythm | peak |
| layout | 左文右图，右侧插图出血到右缘 |
| visual | L1: `cover_barn.png`（占右 52%，贴右缘出血） |
| density | 字数约 40 / 图片 1 张 / 留白约 30% |
| anti_pattern | 禁止居中大标题压图；禁止金色、印章、人物照；禁止出现页码页脚 |
| description | 中文主标「牛只计算机视觉数据资源与跨域检测研究」+ 英文长 title「Cattle Vision Data Resources and Cross-Domain Detection: Progress Report」+ 副标「研究生开题工作进展汇报」+ 汇报人 / 学院 / 日期三行占位 |

### P2 目录

| 字段 | 内容 |
| --- | --- |
| title | 汇报内容 |
| type | catalog |
| role | supporting |
| rhythm | valley |
| layout | 左侧深色栏 + 右侧三条编号条目 |
| visual | 无图（编号块 C3 + 左标题色块 C5） |
| density | 字数约 90 / 图片 0 张 / 留白约 25% |
| anti_pattern | 禁止圆球编号、书法数字、英文比中文抢眼；禁止出现页码页脚 |
| description | 三条：01 网站开发（门户功能与服务端重构）、02 数据收集（134 条候选筛查与 14 个已标注数据集）、03 目标检测测试（已完成三项与待完成两项），每条附一句范围说明与页码区间 |

### P3 章节扉页 01

| 字段 | 内容 |
| --- | --- |
| title | 网站开发 |
| type | section |
| role | transition |
| rhythm | transition |
| layout | 左侧巨型编号 01 + 右侧标题与三条要点 |
| visual | 无图 |
| density | 字数约 70 / 图片 0 张 / 留白约 35% |
| anti_pattern | 禁止满版多色拼接、PART 02 字样、与封面雷同；禁止页脚页码 |
| description | 大数字 01 + 标题「网站开发」+ 三个子要点：CowCV Web 数据门户、Gin 重写与微服务化、存储与前端优化 |

### P4 CowCV Web 数据门户

| 字段 | 内容 |
| --- | --- |
| title | CowCV Web：牛只计算机视觉数据门户 |
| type | content |
| role | supporting |
| rhythm | valley |
| layout | 左图右文，图占 46%，右侧四行功能条目 + 底部结论条 |
| visual | L1: `portal_ui.png`（占左 46%） |
| density | 字数约 230 / 图片 1 张 / 留白约 15% |
| anti_pattern | 禁止把四个功能做成等宽四卡横排；禁止右侧只列名词不写功能边界 |
| description | 说明门户定位（React/Vite 前端 + 服务端），逐条给出四项功能：浏览本地牛只图像数据集、查看数据集详情、下载数据集与模型文件、提交新数据集；并点明它是后续数据收集与检测测试成果的承载平台 |

### P5 服务端重构：从 FastAPI 到 Gin + 微服务

| 字段 | 内容 |
| --- | --- |
| title | 服务端重构：Gin 主服务 + Python 工具微服务 |
| type | content |
| role | supporting |
| rhythm | valley |
| layout | 上部左右双栏对比卡（重构前 / 重构后）+ 下部三段流程链，右侧窄栏放架构图 |
| visual | L1: `arch_stack.png`（占右 34%） |
| density | 字数约 250 / 图片 1 张 / 留白约 12% |
| anti_pattern | 禁止用纯文字罗列技术名词；禁止把 Gin 与 Python 微服务画成互相替代关系 |
| description | 重构前 FastAPI 单体；重构后 Go Gin 承担并发与异步 IO，Python 图像工具独立部署为微服务，经 RPC 实现接口发现与通信，Nginx 反向代理保证前后端同源。结论：并发处理与工具迭代解耦 |

### P6 六种图像预处理工具

| 字段 | 内容 |
| --- | --- |
| title | Gin 后端提供的 6 种图像预处理操作 |
| type | content |
| role | supporting |
| rhythm | valley |
| layout | 上部示意图横条 + 下部表格（工具 / 支持的操作）+ 底部结论条 |
| visual | L1: `preprocess.png`（占上部 32% 高） |
| density | 字数约 200 / 图片 1 张 / 表格 6 行 / 留白约 10% |
| anti_pattern | 禁止表格只填名词不写操作细节；禁止图与表格各自独立无呼应 |
| description | 表格逐行给出：裁剪（按比例居中裁剪，或按百分比、像素指定区域）、缩放（指定目标宽高，只填一边时另一边沿用原图尺寸）、翻转、旋转、去噪（中值滤波）、二值化（segment: true 生成黑白图）。结论：预处理能力由 Gin 暴露，Python 微服务实现 |

### P7 存储与前端优化

| 字段 | 内容 |
| --- | --- |
| title | 存储与前端优化：PostgreSQL + pgvector、Redis、Nest.js |
| type | content |
| role | supporting |
| rhythm | valley |
| layout | 三栏并列卡（每卡：标题条 + 说明 + 关键结论锚底）+ 底部结论条 |
| visual | 无图（图标 FAIcon + 卡片组 C1） |
| density | 字数约 270 / 图片 0 张 / 留白约 12% |
| anti_pattern | 禁止三张深色实色卡；禁止把 pgvector 与 Qdrant 写成替代关系而不说明理由 |
| description | 三卡：① PostgreSQL 启用 pgvector 后可存储嵌入向量，与 Qdrant 同类能力，检索与业务数据同库；② Redis 缓存热点数据集与列表查询；③ Nest.js 优化路由、SEO 与首屏加载速度。结论：数据、缓存、前端三条线各自收敛到一处 |

### P8 章节扉页 02

| 字段 | 内容 |
| --- | --- |
| title | 数据收集 |
| type | section |
| role | transition |
| rhythm | transition |
| layout | 左侧巨型编号 02 + 右侧标题与三条要点 |
| visual | 无图 |
| density | 字数约 70 / 图片 0 张 / 留白约 35% |
| anti_pattern | 禁止与章节扉页 01 样式不同；禁止页脚页码 |
| description | 大数字 02 + 标题「数据收集」+ 三个子要点：134 条候选筛查、17 类任务整理、14 个已标注检测数据集 |

### P9 134 条候选筛查与 17 类任务整理

| 字段 | 内容 |
| --- | --- |
| title | 候选数据集筛查：134 条记录 → 100 条可收录 → 17 类用途 |
| type | content |
| role | hero |
| rhythm | peak |
| layout | 左图右数据：左图 38%，右侧漏斗三段 + 四条任务分布条 |
| visual | L1: `curation.png`（占左 38%） |
| density | 字数约 220 / 图片 1 张 / 留白约 15% |
| anti_pattern | 禁止只摆三个数字不给判断；禁止任务分布只列前四类而不说明其余 |
| description | 逐条登记数据入口、规模、采集条件、标注方式；100 条可收录或有条件收录记录按用途整理为 17 类，其中个体身份识别 27 条、整牛检测与计数 23 条、行为识别 17 条、体尺与体重测量 10 条，另有姿态估计、分割和跟踪等任务。判断：身份识别与整牛检测两类合计过半，构成数据集池的主体 |

### P10 14 个已标注检测数据集的域差异

| 字段 | 内容 |
| --- | --- |
| title | 14 个已标注目标检测数据集：场景、视角与采集差异 |
| type | content |
| role | supporting |
| rhythm | valley |
| layout | 三栏场景卡（室内牛舍与挤奶通道 / 半开放牛场 / 户外牧场与开放网络图像）+ 下部视角与典型差异说明条 |
| visual | 无图（三栏卡 + 视角标签胶囊） |
| density | 字数约 260 / 图片 0 张 / 留白约 12% |
| anti_pattern | 禁止把视角写成笼统的「多视角」；禁止省略典型差异的具名例子 |
| description | 场景覆盖室内牛舍与挤奶通道、半开放牛场、户外牧场和开放网络图像；视角涵盖顶视、斜俯视和侧视。典型差异具名：MooTrack360 的鱼眼畸变与密集遮挡、XGain 的远距离小目标、部分牛场影像的昼夜光照变化。结论：域差异集中在几何畸变、目标尺度与光照三处 |

### P11 章节扉页 03

| 字段 | 内容 |
| --- | --- |
| title | 目标检测测试 |
| type | section |
| role | transition |
| rhythm | transition |
| layout | 左侧巨型编号 03 + 右侧标题与三条要点 |
| visual | 无图 |
| density | 字数约 70 / 图片 0 张 / 留白约 35% |
| anti_pattern | 禁止与前两张章节扉页样式不一致；禁止页脚页码 |
| description | 大数字 03 + 标题「目标检测测试」+ 三个子要点：基础检测精度、域内模型效率、多源留一域零样本泛化 |

### P12 已完成的三项测试

| 字段 | 内容 |
| --- | --- |
| title | 已完成测试：基础精度、域内效率与留一域零样本泛化 |
| type | content |
| role | supporting |
| rhythm | valley |
| layout | 上部示意图 + 下部三栏测试卡（每卡：测试名 + 口径 + 要回答的问题） |
| visual | L1: `lodo_test.png`（占上部 34% 高） |
| density | 字数约 260 / 图片 1 张 / 留白约 12% |
| anti_pattern | 禁止把三项测试写成结果罗列；禁止留一域测试不说明「留一域」的口径 |
| description | 三项测试在 14 个数据集上完成：基础检测精度、域内模型效率测试、多源留一域零样本泛化测试。留一域口径：14 个数据集轮流作为未见目标域，其余作为训练域，用于衡量跨域迁移能力。结论：三项测试构成跨域迁移基准的基线 |

### P13 未完成工作与下一步

| 字段 | 内容 |
| --- | --- |
| title | 未完成测试与下一步安排 |
| type | content |
| role | supporting |
| rhythm | valley |
| layout | 左右双栏：左栏两项未完成测试（缺口标记），右栏下一步安排 + 底部结论条 |
| visual | 无图（缺口用强调色标记） |
| density | 字数约 240 / 图片 0 张 / 留白约 15% |
| anti_pattern | 禁止把未完成项写成免责声明；禁止下一步安排只写时间不写产出物 |
| description | 未完成两项：视觉语言模型零样本检测、困难子集分析测试。右栏下一步：补齐这两项测试并把结果并入基准；把困难子集按鱼眼畸变、远距离小目标、昼夜光照三类固化。结论：两项缺口决定了基准能否覆盖零样本与长尾情形 |

### P14 结束页

| 字段 | 内容 |
| --- | --- |
| title | 感谢与讨论 |
| type | ending |
| role | hero |
| rhythm | peak |
| layout | 居中标题 + 一行工作主线回顾 + 汇报人占位 |
| visual | 无图 |
| density | 字数约 60 / 图片 0 张 / 留白约 40% |
| anti_pattern | 禁止烟花、金装饰、印章；禁止出现页码页脚 |
| description | 「感谢与讨论」+ 一行回顾三段工作主线（数据门户 → 数据收集 → 检测测试）+ 汇报人 / 学院 / 日期占位 |
