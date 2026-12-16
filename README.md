# 小小仓库 · 推箱子

独立的中文 Web 推箱子。奶油纸面、松绿色仓库、原创 CSS 木箱与搬运员；没有账号、联网服务、外部字体或素材请求。

## 仓库与在线试玩

- GitHub：https://github.com/Raingor/sokoban
- GitHub Pages：https://raingor.github.io/sokoban/ （19角色陪伴版已上线，线上26项头像检查及51项完整玩法回归通过；89项单测和严格构建通过）
- main 推送自动测试全部关卡与规则，执行类型检查、构建并发布 Pages。

## 启动与验证

环境：Node 24（本次使用 v24.18.0），npm。

```sh
npm ci
npm run dev
npm test
npm run build
npm run preview
npm run test:browser
GAME_URL=http://localhost:4179 npm run test:browser
```

- 开发：`http://localhost:5179/`
- 生产预览：`http://localhost:4179/`
- 两个端口都启用 `strictPort`；被占用时明确报错，不自动换端口，也不终止其他服务。
- `build` 先执行严格 TypeScript 检查，再由 Vite 打包。
- `base: './'`，可部署到静态子路径；GitHub Pages 的 workflow 和正式发布由主 Agent 统一添加，此目录没有自行创建 workflow 或发布。
- 浏览器测试使用独立 Chrome 上下文，不接管日常浏览器登录态；需要本机安装 Google Chrome。
- `GAME_URL` 可指定开发、生产 preview 或已发布站点；测试不依赖 Vite `/src` 路径或产品作弊入口。

## 怎么玩

把全部木箱推到圆形目标泊位上。箱子归位后显示 ✓，木箱和泊位不只用颜色区分。

- 点棋盘后，用方向键或 WASD 移动；手机点方向按钮。
- 一次只走一格、只推一只相邻箱子，不能穿墙、拉箱或连推。
- 每次合法移动计 1 步；其中推箱动作另计次数。撞墙、被箱子挡住等无效输入不计步。
- 「撤销」或棋盘获得焦点时按 Z，可无限逐步退回，包括最后的通关一步。
- 「重置」重新开始当前关卡，已有步数时先确认；「选择关卡」可自由进入任意一关。
- 全部箱子归位才完成，之后可进入下一间；最后一关提供全部关卡入口。
- 不限时、不惩罚，不实现完备死锁检测或在线求解器；推入死角时请撤销或重置。

24 个原创关卡分成两组：初始仓库 12 关从单箱起步，逐步增加双箱、三箱、柱子、窄门与绕行货架；进阶仓库 12 关由双箱复习开始，再加入三箱、四箱、分隔通道和立柱换位。选关弹窗按章节分组，仍可自由进入任意关卡。难度是体验性编排，不声称严格的数学难度排序；测试解逐步验证每关均可合法通关，进阶组包含多次换位与多箱规划。

## 本地记录

独立版本 key：`puzzle-sokoban-v1`。

只保存版本、所选关卡、每关最佳步数；最佳成绩存在即代表已完成。不保存中途局面或撤销历史，刷新从所选关卡起点开始。完成后撤销不会抹去已获得的完成记录。

JSON 解析、版本、关卡 id、最佳步数字段均校验；损坏数据、非法字段、不支持版本或存储异常安全降级。禁用存储时当次会话仍可完整游戏并显示提示，不保存任何账号或敏感信息。

## 结构

- `src/engine.ts`：纯规则、地图解析/封闭与连通校验、状态、计数、胜利、撤销；无 DOM / 存储依赖。
- `src/levels.ts`：24 个原创关卡，按初始/进阶章节分组，地形与角色/箱子初始化数据分离。
- `src/main.ts`：DOM、聚焦范围内的键盘输入、方向按钮、规则/选关/重置弹窗、结算。
- `src/style.css`：原创暖仓库视觉，地面/墙/目标/实体独立图层，可见焦点与 reduced-motion。
- `src/storage.ts`：版本化进度与异常降级。
- `src/engine.test.ts`、`src/storage.test.ts`、`src/characters.test.ts`：覆盖规则、24 个逐步合法解与存储/陪伴员逻辑的单测。
- `src/solutions.json`：只供单测与浏览器测试使用的关卡合法解，不由产品代码导入，不打包为 UI 作弊入口。
- `scripts/smoke.mjs`：真实 Chrome 键盘与触屏验收、错误采集与截图。

## 原版已实跑的验收（2026-11-20，新增角色前）

| 命令 | 结果 |
| --- | --- |
| `npm test` | 73/73 通过，含每个关卡每一步合法性与最终通关 |
| `npm run build` | 严格 TS + Vite 生产构建通过 |
| `npm run test:browser` | 开发 5179，51/51 检查通过 |
| `GAME_URL=http://localhost:4179 npm run test:browser` | 生产 preview 4179，51/51 检查通过 |
| `npm install` 安装审计 | 0 vulnerabilities |

原版浏览器回归覆盖 1440×900 桌面、390×844 Chrome 移动触屏上下文（isMobile / hasTouch + Playwright tap）、360px 最宽关卡与 reduced-motion；当时真实键盘完成 12 个旧版关卡，在该 Chrome 触屏上下文完成双箱窄门关。没有进行实体手机测试。这是新增 12 关前的历史验收记录，不代表当前 24 关版本的浏览器验收。

截图和 JSON 结果在被忽略的 `artifacts/dev/` 与 `artifacts/preview/`，每组包括：

- `desktop-1440.png`
- `mobile-390.png`
- `mobile-360-reduced-motion.png`
- `victory-first.png`、`victory-final.png`
- `level-picker.png`
- `smoke-results.json`

原版已由主 Agent 独立复核并发布；以上截图与浏览器结果是原版历史记录，不代表新增角色版已通过浏览器或线上验收。已知范围限制仅为上述不保存中局、不做死锁检测/在线求解。

## 新增：19 位仓库陪伴员（2026-11-20）

标题下的「今日陪伴员」显示人物头像和完整名字，点击可展开原生 details 网格，19 位角色全部可选。选择完成后自动收起，Esc 收起并把焦点送回 summary；角色按钮有可访问名称、aria-pressed、图片 alt 与明确焦点。头像不会覆盖棋盘，仍保留原 CSS 搬运员；切换陪伴员不会改变关卡、位置、步数或撤销历史。

- 原人物身份与头像取自获批的 xiaoxiaole 目录，仅复制 19 张 `WebP`，合计 682,082 字节；没有复制全身图、PNG、Three 或兄弟项目运行时依赖。
- `src/characters.ts` / `src/characters.css` 是独立模块，`public/characters-2d/` 存放本项目的头像副本；图片使用 `./characters-2d/<id>.webp`，兼容 Pages 子路径。
- 独立存储 key：`puzzle-sokoban-character-v1`，保存 `{version:1,id}`。读取/写入/访问异常均捕获，损坏 JSON、非法 id 或版本回退自嘲熊；写入失败时仍可在本次会话切换并显示提示。不复用游戏进度 key。
- 新增 `src/characters.test.ts`。本版已实跑 **89/89 单测通过**、`npm run build` 通过；19 张复制文件与源 WebP 逐字节一致，浏览器脚本已通过 `node --check`。
- 子Agent遵照错峰安排未启动浏览器；主Agent随后独立本地与线上均通过26项头像检查和51项玩法回归。下列命令可复验新版。

```sh
GAME_URL=http://localhost:5179 node scripts/characters-smoke.mjs
GAME_URL=http://localhost:4179 node scripts/characters-smoke.mjs
GAME_URL=http://localhost:4179 npm run test:browser
```

角色浏览器脚本使用独立 Chrome 上下文，验证 19 图解码/选择、键盘与 Esc、不重置游戏、刷新持久、损坏/非法/版本/禁用/配额异常存储、360px 折叠与展开无溢出、触屏选择及继续游戏。截图计划写入 `artifacts/characters-desktop.png`、`characters-picker.png`、`characters-mobile-360.png`、`characters-mobile-360-picker.png`，结果写入 `characters-results.json`；仅在实际运行后才产生这些验收产物。

主Agent已推送人物版 `76e468e`，Pages部署44733738922成功，新版线上验收已完成；详见progress.md。

## 新增：进阶仓库关卡包（2026-12-16）

- 总关卡扩为 24 关；前 12 关保持原样，新增的第 13–24 关独立标为「进阶仓库」，从双箱逐渐扩展到四箱与多通道规划。
- 选关器按章节分组并列出关卡说明；总数、章节序号、完成数和最后一关入口均随关卡集自动更新。
- `src/solutions.json` 仍仅供测试脚本使用；每道新增地图均有逐步重放测试，确认移动合法且最后全部箱子归位。
- 刷新行为不变：只保存所选关卡及已完成关卡最佳步数，不保存中途位置或撤销记录。
- 当前修订实际验证：`npm test` 113/113 通过，`npm run build` 严格类型检查与生产构建通过。浏览器 smoke 脚本已扩为 24 关覆盖，本次未运行完整 Chrome 冒烟；未做实体手机验收，也未发布。

## 图标来源

页面 favicon 与界面图标于 2026-11-23 通过 opencli 从 [iconfont.cn](https://www.iconfont.cn/) 搜索采集；图标名称、ID、搜索词与落位见 [ICONS.md](./ICONS.md)。界面图标统一以 `currentColor` 渲染，favicon 使用本项目主题色。
