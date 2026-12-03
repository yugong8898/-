# 面试微前端与 monorepo 专题（2026-12-03）

> 定位：机制深挖＋追问弹药库。场景叙事（背景→问题→解决→收获）见[四大架构专题话术](面试-四大架构专题话术.md) Bondee 节；本题库答「原理与追问」。
> 实证两锚点：Bondee 后台＝**多仓 + qiankun**（yd 快照 7 个独立 git 仓，含 main 宿主）；wlyd 货主端＝**monorepo + qiankun**（pnpm-workspace + catalogs + turbo + 门禁，实测）。两种组合都落地过，是本题最强答法。

## 〇、红线速览

| 可讲 | 不可讲 |
|---|---|
| wlyd monorepo/qiankun 现状（仓库事实：workspace 声明、catalogs、turbo dependsOn、门禁脚本、CODEOWNERS、runtime-vendor、keep-alive manager） | 「门禁/宿主保活是我搭建」——个人贡献范围未逐行核验，讲「团队仓库现状＋我的使用与治理参与」 |
| Bondee 微前端选型决策（本人确认）；多域子应用分批治理 | 「7 个子应用」——7 是 yd 仓数（含宿主）；bondee 配置注册 5 入口；报数按当时配置或讲「多域子应用」 |
| qiankun 框架机制（通用知识） | wlyd globalState `hostTagEvent` 的消费场景——知识卡明确 app-base/app-core 未消费，唯一可能消费方是外部 app-3pl，不编造 |

## 一、总：定义与正交维度（30 秒）

- **monorepo**：单仓管多项目/包的**代码组织**方式；pnpm/yarn workspaces 管依赖安装与链接，Turborepo/Nx 管任务编排与缓存。
- **微前端**：多独立交付单元在**运行时**组合成一个应用的架构；qiankun 是框架无关的实现之一。
- **两者正交**：wlyd＝monorepo+qiankun（同仓三包、运行时宿主加载）；Bondee＝多仓+qiankun。「微前端为啥不用 monorepo」是陷阱问法——先拆维度再答选型。

## 二、微前端机制深挖（qiankun 线，每条挂实证）

1. **加载流**：import-html-entry 拉子应用 HTML→解析脚本/样式→沙箱内执行→暴露 bootstrap/mount/unmount 生命周期。wlyd 子应用侧 `vite-plugin-qiankun` 暴露钩子。
2. **JS 沙箱**：Proxy fakeWindow 代理 window 写操作，子应用间全局变量互不污染；unmount 时副作用快照恢复。沙箱外逃逸面：document/全局事件/localStorage/动态插入样式（见追问 A2）。
3. **样式隔离**：strictStyleIsolation（Shadow DOM，隔离彻底但弹窗挂 body 失效）vs experimentalStyleIsolation（选择器加作用域前缀，兼容好但有泄漏面）；wlyd 另用门禁 `check-element-namespace` 约束 `.el-*` 类名改写。
4. **通信**：initGlobalState 全局状态通道／props 下发宿主能力／自定义事件。wlyd 主应用 props 暴露 navigation/getToken/actions/hostTrack/useUploadValidate；globalState 有 `hostTagEvent`（消费边界见红线）。Bondee 三层：initGlobalState/props/sessionStorage+自定义事件。
5. **保活与路由**：wlyd 用 `loadMicroApp` 手动加载＋自研 `microKeepAliveManager`（非 registerMicroApps 路由自动挂载）；子应用 MemoryHistory、导航由主应用代理；菜单即路由、后端下发切片注入。
6. **共享运行时**：主应用 `runtime-vendor/` 单独打包 vue/element-plus 供子应用复用（externals 思路），减重复加载；代价是版本协商（见追问 B1）。
7. **部署与回滚**：子应用产物独立发布，entry 映射在 Nginx/CDN 侧（wlyd `/ng-app-base/`、`/ng-app-core/`，映射不在仓库内）；独立回滚＝切 entry 指向。

## 三、monorepo 机制深挖（wlyd 实证）

1. **安装层**：pnpm-workspace 声明 `apps/*`、`packages/*`、`shared`；workspace 协议符号链接，shared 改动即时可见。
2. **版本治理**：catalogs 集中锁 `@wlydfe/*`、Vite、Vue、Element Plus、vxe-table——跨应用依赖不分裂。
3. **编排层**：turbo.json 任务图，`dependsOn: ["^build"]` 保证 shared 先于应用构建；缓存＋affected 增量。
4. **门禁层**：husky+lint-staged+commitlint 提交期触发 eslint/prettier/check-element-namespace/check-no-new-scss/check-circular-dependencies；`check-circular-dependencies` 用 TS API+Vue SFC 解析建图、Tarjan 找强连通分量；`no-cross-app-imports` ESLint 规则禁子应用互引、shared 反向引应用——**依赖方向单向是治理核心**。
5. **权属与质量**：CODEOWNERS 目录级 review；e2e 独立工程跑 Playwright（登录/埋点/交互），根 scripts/e2e.js 统一调度。
6. **代价**（主动说）：clone 体积、CI 编排复杂度、权限粒度粗、跨团队 lockstep 耦合、需 infra 投入维护工具链。

## 四、选型对照（决策四因素）

| 因素 | Bondee 多仓+qiankun | wlyd monorepo+qiankun |
|---|---|---|
| 组织边界 | 多团队多 owner，独立权限与发布节奏 | 同团队三应用，统一门禁可治理 |
| 复用密度 | 子应用栈/版本异构，共享弱 | shared 库强复用（API/组件/Hooks/遥测/路由契约） |
| 历史资产 | 7 独立仓各有 CI/CD，迁仓成本>收益 | 新建 monorepo 起步，无迁移包袱 |
| 运行时需求 | 独立部署/回滚/沙箱——monorepo 不提供，仍要 qiankun | 同左，故组合而非二选一 |

**收口句**：「选型看组织边界与复用密度：Bondee 多团队多仓选多仓+qiankun；wlyd 同团队强复用选 pnpm+turbo monorepo+qiankun，用 catalogs 和依赖门禁治理。两种我都落地过。」

## 五、追问弹药库

### A 机制类

- **A1 沙箱原理？** Proxy 代理 fakeWindow 拦截写、读回落真 window；多实例各自 proxy；unmount 恢复快照。答完补逃逸面显深度。
- **A2 什么沙箱不住？** document 操作、addEventListener 全局事件、localStorage、动态 style/第三方 SDK 挂真 window；治理：卸载清理约定＋门禁＋E2E 回归。
- **A3 CSS 隔离怎么选？** Shadow DOM vs 作用域前缀 tradeoff（弹窗/全局组件失效 vs 泄漏面）；wlyd 用前缀策略＋element 命名空间门禁兜底。
- **A4 通信为什么三通道并存？** 状态同步用 globalState、宿主能力用 props（单向可控）、跨应用瞬时通知用自定义事件；sessionStorage 做刷新持久层。按数据生命周期选通道。
- **A5 保活为什么不用 registerMicroApps？** 路由自动挂载随路由卸载；loadMicroApp 手动控制实例生命周期，配合 keep-alive manager 缓存实例与状态；代价是导航代理与内存管理自研（MemoryHistory＋主应用代理）。
- **A6 子应用样式/全局污染怎么排查？** 卸载后快照 diff、Performance/Elements 观察残留节点与监听；门禁前置（no-new-scss/element-namespace）比事后排查便宜。

### B 工程类

- **B1 共享依赖版本冲突？** runtime-vendor externals 要求主子版本协商；catalogs 锁版本是 monorepo 侧解法；多仓侧靠契约版本＋升级窗口（Bondee antd 升级分批即此逻辑）。
- **B2 首屏怎么优化？** entry 预加载/按需 loadMicroApp、共享运行时减重复、子应用产物独立缓存；指标走六步法（见补强清单 P0-2）。
- **B3 子应用加载失败兜底？** entry fetch 重试＋错误边界＋降级独立访问入口；监控上报（wlyd Sentry/遥测 SDK）。
- **B4 路由与菜单谁管？** 主应用代理导航、菜单后端下发切片注入子应用；子应用 MemoryHistory 不碰浏览器 URL——保活与多标签的前提。
- **B5 独立部署回滚怎么做？** 产物独立发布、entry 映射在 CDN/Nginx 侧切换；灰度＝entry 按流量指向新旧产物。
- **B6 monorepo CI 怎么不爆炸？** turbo filter/affected 只跑受影响包＋缓存；提交期门禁只扫 `git diff --cached`；e2e 独立调度不阻塞提交。

### C monorepo 治理类

- **C1 workspace 与 turbo 分工？** 安装层（依赖链接）vs 编排层（任务图/缓存/增量）；catalogs 属安装层版本治理。
- **C2 catalogs 与 overrides/resolutions 区别？** catalogs 是 workspace 级版本目录、声明式集中锁；overrides 是强制覆盖传递依赖——前者治直接依赖分裂，后者治间接依赖冲突。
- **C3 依赖方向怎么治？** ESLint no-cross-app-imports＋Tarjan 循环检测＋shared 不反引应用；架构约定进工具而非文档口头。
- **C4 权限粒度粗怎么办？** CODEOWNERS 目录级强制 review；敏感目录加保护分支规则。
- **C5 shared 包发版策略？** 仓内 workspace 协议直连（原子变更）；对外消费才发版锁版本——wlyd `@wlydfe/*` 走 catalogs 锁版即对外包思路。

### D 选型组织类

- **D1 为什么不用 iframe？** 隔离最彻底但路由/弹窗/登录态/通信体验成本高、UI 割裂；适合强隔离低交互场景（第三方嵌入）。
- **D2 为什么不用 Module Federation？** 构建时共享协商、webpack 生态绑定、运行时治理（沙箱/生命周期）弱；qiankun 框架无关＋沙箱成熟。MF 适合同栈强共享、可接受构建耦合。
- **D3 Bondee 为什么不用 monorepo？** 第四节四因素：组织边界/历史资产/运行时隔离/栈异构；补一句「monorepo 不解决运行时隔离，迁了仍要 qiankun」。
- **D4 什么时候该迁 monorepo？** 同团队长期维护＋共享密度上升＋有 infra 投入；否则多仓仍是正解。反向问「wlyd 为何不拆多仓」：shared 契约强复用＋统一门禁收益大于独立发布诉求（运行时隔离已由 qiankun 提供）。
- **D5 选型叙事与追问边界（吸收自原技术选型参考，2026-12-03）**：30 秒个人版：「我在 Bondee 担任前端组长，承担运营后台微前端选型，采用 Umi Max＋qiankun，主应用提供共享登录/权限/路由，按业务域组织子应用，后续推进 6 服务 AntD 大版本升级；关注点是业务边界与存量演进。」边界五条：为何不单体须补当时真实耦合问题，不套「独立发布互不阻塞」；比较候选无本人记录直说未深入验证；拆分按实际域（用户/资源/工具/财务），注册数按当时版本；沙箱/样式隔离/依赖共享配置按原项目代码核对，不背成全部本人设计；选型决策≠全量代码原创。

## 六、证据指针与面试前准备

- wlyd：`fe-match-end/web-match-owner/pnpm-workspace.yaml`（catalogs 实测）、`turbo.json`、`scripts/check-*.js`、`CODEOWNERS`、`apps/app-main/src/micro/`（micro-apps.ts/keep-alive-manager.ts/actions.ts）、`runtime-vendor/`。
- Bondee/yd：`bondee/admin/spatio-clotho-micro-admin-main/config/qiankun.ts:45-74`（5 入口）；yd 七仓 `.git` 实测（多仓事实）。
- 准备动作：① 确认本人在 monorepo 门禁/宿主保活的贡献范围（未核验前按红线讲）；② 通读 micro-apps.ts 与 keep-alive-manager.ts 备一例可追问细节；③ 子应用报数口径按当时配置核准。