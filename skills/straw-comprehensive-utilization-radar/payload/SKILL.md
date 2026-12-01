---
name: "straw-comprehensive-utilization-radar"
version: "1.0.0"
display_name: "秸秆综合利用招投标商机雷达"
display_name_en: "Straw Comprehensive Utilization Tender Radar"
description_zh: "查询农作物秸秆打捆离田、收储运、还田及肥料化、饲料化、能源化、基料化、原料化和炭化利用项目、设备与服务招中标线索。默认全国近30天第1页，按需核验秸秆种类与来源、收储半径、季节规模、含水杂质、预处理、利用路线、产能产品、环保安全、工程设备、运营验收和金额口径；区分设备采购、工程建设、收储作业、运营服务、技术服务及秸秆或资源化产品采购，不把纯禁烧巡查、其他农业废弃物、林业剩余物、一般生物质或单纯秸秆购销默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender, award, and procurement leads for crop-straw baling and field removal, collection, storage, transport, field return, and fertilizer, feed, energy, substrate, material, or biochar utilization projects, equipment, and services. Default to page one nationwide for the past 30 days. When requested, verify straw type and source, collection radius, seasonal volume, moisture and impurities, pretreatment, utilization route, capacity and outputs, environmental and safety controls, equipment or works scope, operations, acceptance, and price basis. Distinguish equipment, construction, collection operations, operations services, technical services, and straw or recovered-product procurement. Exclude standalone burning-control patrols, other agricultural waste, forestry residues, generic biomass projects, and simple straw trading unless requested. Analysis defaults to six calendar months with sample limits; keyword matches do not prove eligibility or an open opportunity."
description: "查询农作物秸秆打捆离田、收储运、还田及肥料化、饲料化、能源化、基料化、原料化和炭化利用项目、设备与服务招中标线索。默认全国近30天第1页，按需核验秸秆种类与来源、收储半径、季节规模、含水杂质、预处理、利用路线、产能产品、环保安全、工程设备、运营验收和金额口径；区分设备采购、工程建设、收储作业、运营服务、技术服务及秸秆或资源化产品采购，不把纯禁烧巡查、其他农业废弃物、林业剩余物、一般生物质或单纯秸秆购销默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询黑龙江近30天秸秆综合利用招投标商机，先展示第1页，并按打捆离田、收储运、还田、肥料化、饲料化、能源化和原料化分类。"
- "核验我提供的秸秆综合利用项目公告，整理秸秆种类与来源、收储半径、含水杂质、预处理、利用路线、处理能力、产品去向、环保安全、验收和价格口径。"
- "分析秸秆综合利用招中标情况，未指定时间时默认近6个月，区分设备采购、工程建设、收储作业、运营服务、技术服务和产品采购，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find straw comprehensive utilization tender opportunities in Heilongjiang from the past 30 days, starting with page one and grouping baling or field removal, collection and storage, field return, fertilizer, feed, energy, and material use."
- "Check my straw utilization notice for stated straw type and source, collection radius, moisture and impurities, pretreatment, utilization route, capacity, product destination, environmental and safety controls, acceptance, and price basis."
- "Analyze tenders and awards for straw comprehensive utilization, defaulting to the past six calendar months when unspecified, separating equipment, construction, collection operations, operations services, technical services, and product procurement while disclosing coverage and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 秸秆综合利用招投标商机雷达

## 定位与能力范围

面向水稻、小麦、玉米、油菜、棉花等农作物秸秆离田、收储、运输、加工和综合利用项目，查询采购公告、中标结果、采购意向及有边界的市场样本。优先处理用户提供的文件或链接；不代替农艺方案、工艺设计、环境影响评价、安全评价、产品合规或投标资格审查。

- 默认`keyword`为`秸秆综合利用|秸秆资源化利用|农作物秸秆综合利用|秸秆收储运|秸秆收储中心|秸秆打捆离田|秸秆离田服务|秸秆还田服务|秸秆饲料化|秸秆肥料化|秸秆能源化|秸秆基料化|秸秆原料化|秸秆炭化|秸秆生物质燃料|秸秆成型燃料|秸秆压块|秸秆颗粒|秸秆打捆机|秸秆粉碎机|秸秆压块机|秸秆颗粒机`。竖线为OR；生物质、颗粒、压块、炭化和有机肥词可能跨行业，必须核验农作物秸秆来源及实际用途。
- 区分打捆、搂草、捡拾、粉碎、离田、装卸、运输、收储中心、堆场和消防，以及还田、肥料化、饲料化、燃料化、发电供热、沼气、食用菌或育苗基质、板材造纸、纤维材料、热解炭化和其他原料化路线。不同秸秆种类、工艺和产品不强行归并。
- 不把尾菜、菌渣、畜禽粪污、果枝、林业剩余物、生活垃圾、一般工业固废或市政污泥默认归入；纯秸秆禁烧宣传巡查、遥感监控、消防值守、普通农机采购、单纯秸秆购销或没有综合利用证据的一般生物质项目单独标注或排除。
- 区分设备采购、工程建设或EPC、打捆离田与收储运作业、运营维护、技术咨询与检测、秸秆原料采购和资源化产品采购。仅凭“循环农业”“绿色低碳”“示范项目”不能补造路线、产能、补贴、减排或收益。
- 深度核验秸秆种类、来源区域、收集半径、作业季节、预计或保底量、含水率、杂质、腐霉和禁限物、打捆规格、运输储存、消防间距、预处理、工艺路线、设备组成、处理能力、产品规格与去向、厂房公用工程、安装调试、培训质保和绩效验收；原文未核实时标“待核验”。
- 核验粉尘、噪声、废水、废气、臭气、可燃粉尘、火灾风险、热解气或沼气、灰渣和二次污染要求。不得由路线推断排放标准、节能率、减排量、碳收益、肥料登记、饲料许可或产品销售资格。
- 分列设备、土建、公用工程、机械作业、运输、收储、运营服务、秸秆原料和资源化产品金额，保留预算、中标、合同、补贴、单价、总价、含税口径和币种。`projectMoney`不自动认定为预算、中标价或合同额；不同路线、产能、服务期和计价单位不可比时不做低价排名。

## 执行模式与默认范围

1. 找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大到全国查询。列表阶段不为补齐技术字段逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 统计、对比或趋势分析未指定时间时，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源与哈希已核实，但本包真实API、平台上传安装及授权后首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 黑龙江
python scripts/query_bid.py analysis --area 黑龙江
python scripts/query_bid.py query --area 黑龙江 --keyword "秸秆打捆离田|秸秆收储运|秸秆能源化" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用默认值，不连续追问。
2. 将候选按打捆离田、收储运输、还田和肥料化、饲料化、能源化、基料化、原料化或炭化路线分类，并保留用户原词。对跨行业词依据标题、摘要或正文核验秸秆来源与综合利用用途，不静默纳入其他废弃物或一般生物质项目。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、秸秆种类与利用路线、项目类型、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验按原文整理秸秆来源、收储体系、作业与预处理、工艺路线、工程与设备范围、处理能力、产品用途、环保安全、公用工程、交付安装、运营绩效、验收、资格和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；设备采购、工程建设、作业服务、运营服务、原料与产品采购不直接比价，样本占比不称市场份额。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先说明地域、实际日期、页次、原始与筛选后条数以及核验层级，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 范围 | 秸秆种类、收储或利用路线、设备/工程/作业/运营/产品采购、证据层级 |
| 技术环保 | 来源半径、含水杂质、预处理、工艺与产能、产品去向、粉尘火灾及二次污染；未核验写待核验 |
| 商务交付 | 模式、服务期、作业或建设期、安装调试、绩效验收、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询黑龙江近30天秸秆综合利用招投标商机，先展示第1页，并按打捆离田、收储运、还田、肥料化、饲料化、能源化和原料化分类。
2. 核验我提供的秸秆综合利用项目公告，整理秸秆种类与来源、收储半径、含水杂质、预处理、利用路线、处理能力、产品去向、环保安全、验收和价格口径。
3. 分析秸秆综合利用招中标情况，未指定时间时默认近6个月，区分设备采购、工程建设、收储作业、运营服务、技术服务和产品采购，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、政策支持或技术路线当成资格结论、中标保证、补贴承诺、产品许可、碳收益或环保绩效；不补造秸秆数量、含水率、产能、工艺参数、排放、减排、收益、标准、认证和交付条件。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及可燃粉尘、堆场消防、热解气、沼气、压力设备、机械电气、环境、肥料或饲料产品合规时，以采购文件及专业人员意见为准。
