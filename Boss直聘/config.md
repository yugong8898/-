# Boss直聘半自动投递 · 执行配置

## 求职者
- 王新骏，资深前端工程师，8 年以上经验；求职状态及到岗时间待本人最新确认
- 简历主版：`/Users/limengxiao/workspace/求职资料/简历/简历-王新骏-资深前端版.md`（当前对外事实源；从2018.03茅台文化研究会起）
- 打招呼话术库：`/Users/limengxiao/workspace/求职资料/Boss直聘/greetings.md`（素材块 + JD 匹配生成规则：逐条对 JD 核心要求匹配简历证据组装，按招聘者称呼个性化开场，不固定强调年限或组长，数字与主稿一致）

## 筛选条件（2026-11-27 用户确认）
- 城市：北京
- 搜索关键词：资深前端工程师、前端开发工程师（React / Vue3 + TS 方向优先）；可补充"前端架构"
- 薪资底线：30K（低于 30K 直接跳过；面议职位可纳入但标注"薪资面议"）
- 排除：外包/驻场岗位、经验要求 1-3 年的初级岗、与简历明显不符的岗位
- 加分项：微前端、多端（小程序/Hybrid/RN）、国际化、AI 工程化、Node 全栈

## 执行规则
- 模式：**半自动**——先出候选清单给用户确认，用户回复"投"（或指定编号）后才执行投递；未确认不得点"立即沟通"
- 每日投递上限：20 个
- 操作节奏：每次点击间隔随机 30–90 秒；出现验证码/风控提示立即停止并请用户人工处理
- 约面试、谈薪类消息：只汇总转给用户决定，不自动承诺
- 普通问题（在职状态、到岗时间、技术栈细节等）：可基于简历代答，答不了转用户

## 浏览器通道（重要，2026-11-30 更新）
- 用 node-repl MCP + `@qoder-space/in-app-browser` SDK（Qoder 内置浏览器，用户已登录 Boss直聘，账号：王新骏）。旧 browser-use MCP 已失效，不要再调用
- 初始化：`var { createBrowserAgent } = await import('@qoder-space/in-app-browser'); var agent = await createBrowserAgent(); var browser = await agent.browsers.get('in-app');`，`tabs.list()` 复用已有页或 `tabs.new()` 新建
- 点击等指针操作前必须 `tab.activate()` 且内置浏览器面板可见；报 NATIVE_BROWSER_VIEWPORT_UNAVAILABLE = 请用户打开 Browser 面板，不得用脚本点击绕过
- SDK 绑定会过期（target closed）：操作前重新 `tabs.get(id)` 取新绑定；页面本身通常还活着
- Boss 反爬规律：搜索/推荐列表页约 10 秒后被关；详情页稳定但连续导航 5+ 次后也会被关 → 每个职位「新开标签→提取→关闭」；列表页薪资是加密字体，明文薪资在详情页
- 不要用 chrome-devtools 独立 Chrome：webdriver 标记会被 Boss 反自动化检测清空页面
- 出现验证码/风控提示立即停止并请用户人工处理

## 状态文件
- `/Users/limengxiao/workspace/求职资料/Boss直聘/state.json`：已打招呼职位（去重）、待确认清单、面试安排、执行日志
- 每轮执行后更新；投递前必须先查重，已联系过的职位不重复打招呼

## 汇报格式
- 中文；以「honey 王」起句，末尾「wang 工」
- 清单含：职位名 / 公司 / 薪资 / 匹配点 / 拟发打招呼话术