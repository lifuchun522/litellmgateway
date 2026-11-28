# LiteLLM Gateway UI 设计体系规范

- 规范版本：1.0
- 状态：设计方向已确认；Figma 基础与组件已创建；核心业务屏幕原型待续
- 设计语言：zh-CN 优先
- Figma 文件：[LiteLLM Gateway · UI Design System](https://www.figma.com/design/ywnGYS3TWGiFuSkjPpY9On)
- 适用范围：管理控制台的视觉、组件、布局、交互和前端 Design Token 映射

> 本文件定义目标 UI 设计体系，不替代源码逆向事实，也不自动声明设计中的业务能力已经在后端实现。现有业务事实以 \`docs/meta-model/\`、\`docs/ontology/yaml/mu-ui-model.yaml\` 和源码为准。

## 1. 已确认的设计决策

| 维度 | 决策 |
|---|---|
| 视觉方向 | A：现代企业级 SaaS，简洁、专业、信息密度适中 |
| 默认主题 | Light；Dark 为后续扩展目标 |
| 产品范围 | Gateway + Observability |
| 界面语言 | 中文优先；稳定 ID、代码标识、模型名、路径和协议字段保留原文 |
| 设计与实现 | Figma 与前端 CSS Design Token / Component 对齐 |
| 重点工作区 | 模型与供应商、API Key、智能路由、调用日志、多租户治理 |

设计原则：

1. **Developer First**：优先呈现模型接入、密钥、路由、请求追踪等开发者高频任务。
2. **Operational Clarity**：Token、请求量、延迟、错误率和费用等运营信息应可比较、可追溯。
3. **Governance by Default**：租户、团队、角色、配额和审计是信息架构中的一等概念。
4. **Progressive Disclosure**：列表先呈现决策所需字段，复杂策略和原始请求详情放入详情页、抽屉或二级面板。
5. **Consistent States**：成功、警告、失败、禁用、加载和空状态使用一致的语义表达。

## 2. 与当前代码库的边界

### 2.1 当前已核验的实现基线

以下内容来自仓库现有逆向文档与源码索引，是当前实现事实：

- 当前被逆向系统为 \`SYS-qvsu-openapi\`，是单体 Spring Boot 应用；管理界面采用 Thymeleaf 服务端渲染，并使用 jQuery、Bootstrap 3 和 bootstrap-table。
- 管理端会话认证走 Apache Shiro；\`/admin/open/**\` 属于管理端，\`/open/**\` 是第三方调用入口，网关运行期通过 \`appKey\` 与 HmacSHA256 签名校验。
- 当前 OpenAPI 域已建模的能力包括第三方应用管理、开放接口管理、应用与接口授权、调用日志、接口文档，以及网关鉴权和代理转发。
- 当前调用日志模型包含 \`trace_id\`、应用标识、请求路径与方法、请求/响应报文、耗时、状态和客户端 IP，并有统计与 CSV 导出能力。
- 当前已核验的网关鉴权能力**没有限流实现**；缓存容量清理阈值不等于流量限流。
- 当前系统管理域包含用户、角色、菜单、部门、岗位等平台主数据。

### 2.2 目标设计与当前事实的区分

本设计体系中的下列内容是目标产品方向或待实现能力，不能仅凭 Figma 原型视为已经存在：

| 目标设计项 | 当前基线状态 | 设计约束 |
|---|---|---|
| Provider / Model 目录 | 当前已核验业务模型未定义独立的 LLM Provider / Model 管理能力 | 作为目标扩展设计；接入真实后端前不得伪造运行状态 |
| 智能路由、权重、Fallback | 当前已核验网关代理以接口目标地址和超时为核心，未建立模型路由策略模型 | 作为目标扩展设计；权重、优先级和回退状态必须由后端策略数据驱动 |
| Token 与费用分析 | 当前调用日志基线有请求、耗时、状态等字段；Token / 费用字段未在上述基线中确认 | 指标卡和图表先作为目标信息架构；上线前核对数据来源和口径 |
| 多租户治理 | 当前已核验用户/角色/部门权限模型，不等同于租户隔离模型 | 作为目标扩展设计；租户边界、数据隔离和授权必须由后端落实 |
| 限流与配额 | 当前已核验网关没有限流实现 | UI 可预留策略表达，但不得展示“已生效”或“限流中”等虚假运行状态 |

**重要约束**：不得为迎合新视觉稿而改写 \`mu-ui-model.yaml\` 中的逆向事实。只有当菜单、路由、权限、行为和数据契约在代码中真实落地后，才同步更新 MU UI 模型及相关元模型。

## 3. Figma 文件结构与交付状态

Figma 文件采用当前 Starter 计划可用的三页结构：

| 页面 | 内容 | 状态 |
|---|---|---|
| \`00 Overview\` | 设计目标、核心原则、六个目标工作区 | 已创建 |
| \`01 Foundations\` | 色彩、语义色、字体、间距、圆角 | 已创建 |
| \`02 Components & Console\` | 组件库、图标、治理模式；预留业务原型区域 | 组件与模式已创建；六个业务屏幕尚未创建 |

当前 Figma 已创建的基础资产：

- Variable collections：\`Primitives\`（45 色值）、\`Color\`（31 个语义色）、\`Spacing\`（11 个间距）、\`Shape\`（8 个圆角）、\`Typography\`（3 个字体族）。
- Text styles：8 个，包括 \`Display/Hero\`、\`Heading/H1\`、\`Heading/H2\`、\`Heading/H3\`、\`Body/Default\`、\`Body/Small\`、\`Label/Medium\`、\`Data/Mono\`。
- Effect styles：\`Shadow/Panel\`、\`Shadow/Overlay\`。
- Components：\`Button\`、\`StatusBadge\`、\`NavigationItem\`、\`TextField\`、\`MetricCard\`、\`ModelTag\`。
- Icon components：\`Icon/Overview\`、\`Icon/Models\`、\`Icon/Keys\`、\`Icon/Routing\`、\`Icon/Activity\`、\`Icon/Tenants\`、\`Icon/Settings\`、\`Icon/Search\`。

### 3.1 计划限制说明

当前 Figma Starter 计划限制文件最多 3 个页面，并限制本次会话可使用的 Figma MCP 工具调用量。为保留完整交付范围，组件和治理模式已合并到第三页，六个核心业务屏幕及最终截图校验暂未完成。

当前 Figma 的 \`Color\` collection 实际只包含 \`Light\` mode。虽然语义命名已为暗色主题预留，但**Dark mode 尚未在 Figma 中创建或验证**；需要具备多 mode 能力的 Figma 计划后再补齐。不得将其描述为已交付的双主题系统。

## 4. Foundations：视觉基础

### 4.1 色彩

| 语义 | Light 值 | 用途 |
|---|---|---|
| Brand / Primary | \`#2563EB\` | 主操作、选中态、关键链接 |
| Brand / Hover | \`#1D4ED8\` | 主操作悬停 |
| Canvas | \`#F8FAFC\` | 应用工作区背景 |
| Surface | \`#FFFFFF\` | 卡片、表格、弹层表面 |
| Text / Primary | \`#0F172A\` | 标题与主要内容 |
| Text / Secondary | \`#475569\` | 次级说明 |
| Text / Tertiary | \`#64748B\` | 辅助信息 |
| Border / Default | \`#E2E8F0\` | 默认边框和分隔线 |
| Success | \`#16A34A\` | 成功、健康 |
| Warning | \`#D97706\` | 警告、临界 |
| Error | \`#DC2626\` | 失败、危险 |
| Violet | \`#7C3AED\` | 辅助图表序列或模型类别 |

颜色使用规则：

- 优先引用语义色，不在组件中直接复制 HEX。
- 状态不能只靠颜色区分，必须同时提供文字、图标或形状提示。
- 图表使用固定序列色，避免每张图临时挑色；同一指标跨页面保持同色。
- 大面积背景保持低饱和中性色，品牌色只用于动作和重点信息。

### 4.2 字体

| 场景 | 字体 | 规则 |
|---|---|---|
| 中文 UI | Noto Sans SC | 页面标题、表单、表格和说明 |
| 拉丁字符 | Inter | 英文标签、导航、产品名称 |
| 数值与代码 | JetBrains Mono | Token、费用、ID、Key 片段、Trace ID、代码 |

字号与行高：

| Style | 字号 / 行高 | 用途 |
|---|---:|---|
| Display/Hero | 32 / 40 | 封面或一级介绍 |
| Heading/H1 | 24 / 34 | 页面标题 |
| Heading/H2 | 20 / 28 | 主要区块标题 |
| Heading/H3 | 16 / 24 | 卡片标题 |
| Body/Default | 14 / 22 | 默认正文 |
| Body/Small | 12 / 18 | 辅助说明 |
| Label/Medium | 12 / 18 | 表单标签、表格列名 |
| Data/Mono | 12 / 18 | 数值、标识符和代码 |

### 4.3 间距与圆角

间距采用 4px 基础单位：

\`0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64 px\`

圆角：

| Token | 值 |
|---|---:|
| radius/none | 0 |
| radius/xs | 4 |
| radius/sm | 6 |
| radius/md | 8 |
| radius/lg | 12 |
| radius/xl | 16 |
| radius/2xl | 24 |
| radius/full | 9999 |

默认卡片圆角为 12px；输入框、按钮和菜单项通常为 8px；标签使用 full 圆角。

### 4.4 阴影

- \`Shadow/Panel\`：轻量阴影，用于卡片和浮层边界。
- \`Shadow/Overlay\`：较强阴影，用于 Dialog、Drawer、Popover。
- 页面层级优先通过背景、边框和留白建立，不依赖重阴影。

## 5. Layout：应用壳与页面网格

桌面端基准画布为 1440px 宽。

| 区域 | 目标尺寸 / 规则 |
|---|---|
| 左侧导航 | 240px 固定宽；窄屏可折叠 |
| 顶部工具栏 | 68px 高 |
| 主内容区 | 自适应；页面内边距 32px |
| 卡片间距 | 16px 或 24px |
| 表单字段高度 | 默认 40–42px |
| 页面标题区 | 标题、说明、面包屑与主操作分组 |
| 数据表 | 表头固定语义；行高建议 48–56px；操作列靠右 |

响应式建议（目标规范，尚未绑定当前实现）：

- \`>=1280px\`：完整侧栏、完整 KPI 网格和多列布局。
- \`768–1279px\`：侧栏可折叠；指标卡改为 2 列；复杂筛选允许换行。
- \`<768px\`：导航改为抽屉；表格采用明确的横向滚动或卡片摘要，不强行压缩关键字段。

## 6. Components：组件规范

### 6.1 已创建组件

| Component | Properties / Variants | 约束 |
|---|---|---|
| Button | \`Size=Small/Medium/Large\` × \`Variant=Primary/Secondary/Ghost\`，共 9 个变体 | 主页面只保留一个 Primary 主操作；危险操作需独立危险语义 |
| StatusBadge | \`Status=Success/Warning/Error/Info/Neutral\`，共 5 个变体 | 标签文字必须与状态语义一致 |
| NavigationItem | \`State=Default/Active\`，共 2 个变体 | Active 表示当前路由，不表示权限 |
| TextField | \`Label\`、\`Placeholder\` 文本属性 | 标签与占位符不能互相替代 |
| MetricCard | \`Title\`、\`Value\`、\`Delta\` 文本属性 | 数值和变化周期必须有明确口径 |
| ModelTag | \`Model\` 文本属性 | 用于模型标识，不表达健康状态 |

### 6.2 组件状态要求

后续组件扩展至少应覆盖：

- Button：Default、Hover、Focus、Disabled、Loading。
- TextField：Default、Focus、Error、Disabled、ReadOnly。
- Data Table：Loading、Empty、Error、Selected、Row Action。
- Dialog / Drawer：Default、Submitting、Success、Failure。
- API Key：Active、Expired、Revoked、Rotation Pending；状态必须由真实密钥状态驱动。

当前已创建的 Button 组件仅覆盖尺寸和视觉 Variant，尚未创建上述交互状态变体。

### 6.3 网关领域组件（待建）

- ProviderCard / ProviderStatus
- ModelCard / ModelTag
- RoutingRuleCard / RoutingPriority / FallbackChain
- ApiKeyRow / SecretReveal / QuotaMeter
- RequestTraceHeader / RequestLogRow / LatencyPill
- TenantSwitcher / TenantQuota / TeamRoleBadge

领域组件应复用基础 Button、Badge、Input、Card 和语义 Token，不应各自引入独立色板或圆角体系。

## 7. 信息架构与核心页面模板

以下为目标 IA。页面原型尚未写入 Figma；实现前必须对照后端 API、数据模型、菜单和权限确认。

| 页面 | 主要内容 | 关键交互 |
|---|---|---|
| 01 运营总览 | 请求量、成功率、延迟、Token / 费用趋势、模型使用分布、异常请求 | 时间范围、租户筛选、图表下钻 |
| 02 模型与供应商 | Provider、模型目录、连接状态、模型能力和配置摘要 | 添加 Provider、模型测试、启停 |
| 03 API Key 管理 | Key 名称、所属租户/团队、权限、配额、有效期、最近使用 | 创建、复制一次性 Secret、轮换、撤销 |
| 04 智能路由 | 匹配条件、模型目标、优先级、权重、Fallback、超时策略 | 编辑规则、试运行、发布、回滚 |
| 05 调用日志 | Trace ID、时间、应用/租户、模型、状态、耗时、Token、费用 | 搜索、过滤、查看请求详情、导出 |
| 06 租户与治理 | 租户、团队、成员、角色、配额、预算和审计摘要 | 创建租户、分配成员、配置策略 |

### 7.1 页面共同结构

每个页面遵循：

1. Breadcrumb + 页面标题 + 一句话说明。
2. 右侧主操作区（如新增、导出、发布）。
3. 可选 KPI / 状态摘要区。
4. 筛选器与搜索区。
5. 主内容区（表格、卡片、图表或策略编辑器）。
6. 详情抽屉 / 二级页面用于复杂内容。
7. 明确的 Loading、Empty、Error 和 Permission Denied 状态。

### 7.2 调用日志字段约束

当前后端已核验字段与目标扩展字段必须分开：

- 当前基线字段：\`trace_id\`、应用标识、请求路径、请求方法、请求/响应报文、耗时、状态、客户端 IP。
- 目标扩展字段：Provider、Model、Prompt Tokens、Completion Tokens、Total Tokens、费用、Route Rule、Tenant ID。
- 目标扩展字段在数据库/API 尚未提供前，必须隐藏或明确标注“未接入”，不能用静态示例数据伪装为真实监控。

## 8. 安全与治理交互

1. API Secret 默认掩码；创建时如需明文展示，应只展示一次并明确提示妥善保存。
2. Rotate / Revoke / Publish 等破坏性或高影响操作必须二次确认，并说明影响范围。
3. 租户、团队、角色和数据范围必须由服务端授权决定；前端隐藏按钮不能替代后端鉴权。
4. 路由规则发布应区分 Draft、Validated、Published、Failed 等状态，状态由服务端返回。
5. 请求详情中的敏感 Header、Secret、个人数据应按权限脱敏。
6. 所有密钥变更、策略发布、权限调整应保留审计记录；若后端未提供审计数据，界面不得显示虚构记录。

## 9. Figma ↔ Frontend Token 映射

Figma Variable 使用小写 slash hierarchy；Web CSS 使用 \`--lg-\` 前缀的 kebab-case。

| Figma Variable | CSS Custom Property |
|---|---|
| \`bg/canvas\` | \`--lg-color-bg-canvas\` |
| \`bg/surface\` | \`--lg-color-bg-surface\` |
| \`text/primary\` | \`--lg-color-text-primary\` |
| \`text/secondary\` | \`--lg-color-text-secondary\` |
| \`border/default\` | \`--lg-color-border-default\` |
| \`action/primary\` | \`--lg-color-action-primary\` |
| \`action/primary-hover\` | \`--lg-color-action-primary-hover\` |
| \`status/success-bg\` | \`--lg-color-status-success-bg\` |
| \`spacing/4\` | \`--lg-spacing-4\` |
| \`radius/md\` | \`--lg-radius-md\` |
| \`family/ui\` | \`--lg-font-family-ui\` |
| \`family/mono\` | \`--lg-font-family-mono\` |

CSS 起始映射（供后续前端实现使用；不是已提交的运行时代码）：

\`\`\`css
:root {
  --lg-color-bg-canvas: #f8fafc;
  --lg-color-bg-surface: #ffffff;
  --lg-color-bg-subtle: #f1f5f9;
  --lg-color-text-primary: #0f172a;
  --lg-color-text-secondary: #475569;
  --lg-color-text-tertiary: #64748b;
  --lg-color-border-default: #e2e8f0;
  --lg-color-action-primary: #2563eb;
  --lg-color-action-primary-hover: #1d4ed8;
  --lg-color-status-success-solid: #16a34a;
  --lg-color-status-warning-text: #b45309;
  --lg-color-status-error-text: #b91c1c;

  --lg-spacing-1: 4px;
  --lg-spacing-2: 8px;
  --lg-spacing-3: 12px;
  --lg-spacing-4: 16px;
  --lg-spacing-6: 24px;
  --lg-spacing-8: 32px;

  --lg-radius-sm: 6px;
  --lg-radius-md: 8px;
  --lg-radius-lg: 12px;
  --lg-radius-xl: 16px;

  --lg-font-family-ui: "Noto Sans SC", Inter, system-ui, sans-serif;
  --lg-font-family-latin: Inter, system-ui, sans-serif;
  --lg-font-family-mono: "JetBrains Mono", ui-monospace, monospace;
}
\`\`\`

### 9.1 当前前端落地约束

当前代码库是 Thymeleaf + jQuery + Bootstrap 3 + bootstrap-table，不应因为设计稿而默认引入 React/Vue 或替换现有前端架构。

建议增量落地：

1. 在现有静态资源 CSS 体系中新增 Gateway Token 样式文件（建议路径：\`open-api/qvsu-openapi/src/main/resources/static/ruoyi/css/litellm-gateway-tokens.css\`）。
2. 在现有 \`ry-ui.css\` / \`style.css\` 加载之后引入 Token CSS，避免覆盖顺序不可控。
3. 先统一颜色、字体、间距、圆角和 Focus 样式，再逐个迁移 Button、Input、Badge、Metric Card 和 Table。
4. bootstrap-table 的表头、行高、空状态、分页和操作列应通过统一覆盖样式治理。
5. 页面迁移时保留现有 URL、HTTP 方法、权限码、菜单 ID 和服务端行为；任何契约变化必须单独评审。

## 10. 命名与交付约定

- Figma Pages：数字前缀 + Pascal/Title Case，例如 \`01 Foundations\`。
- Variables：小写 slash hierarchy，例如 \`color/bg/canvas\`、\`spacing/4\`。
- Components：PascalCase，例如 \`Button\`、\`StatusBadge\`。
- Variants：\`Property=Value\`，例如 \`Size=Medium, Variant=Primary\`。
- CSS variables：\`--lg-{category}-{role}\`。
- 中文文案优先；API 字段、HTTP 方法、模型名、Trace ID、稳定 ID 和代码路径保持原文。

## 11. 验收清单

### 已完成

- [x] 用户确认视觉风格、主题、范围、语言和设计实现关系。
- [x] Figma 三页结构与 Overview 页面。
- [x] Primitives、Color、Spacing、Shape、Typography collections。
- [x] 8 个 Text Styles、2 个 Effect Styles。
- [x] Button / StatusBadge / NavigationItem Variants。
- [x] TextField、MetricCard、ModelTag 和 8 个 SVG Icon components。
- [x] 治理模式说明与组件/变量的初步映射。
- [x] 本规范写入项目文档。

### 待完成

- [ ] 在支持更多 Figma MCP 调用的计划额度下补齐 6 个核心业务屏幕原型。
- [ ] 对 Figma 页面和关键组件进行截图视觉校验。
- [ ] 创建并验证 Dark mode。
- [ ] 扩展领域组件与组件交互状态。
- [ ] 将 CSS Token 文件与组件样式实际落入前端，并进行浏览器回归。
- [ ] 对照后端契约确认模型路由、Token/费用、多租户、配额和审计能力的真实数据来源。
- [ ] 当功能真实实现后，再同步更新 MU UI 模型、接口索引和业务能力文档。

---

**维护原则**：本设计规范是目标 UI 设计语言的唯一入口；逆向元模型继续作为当前系统事实的权威来源。设计目标、当前实现和未来能力必须始终明确区分。
