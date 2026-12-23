# 清账 Ultra — 完整程序说明文档

## 1. 项目定位与核心解决的痛点

**清账 Ultra (QingZhang Ultra)** 是一款面向 iPhone 用户的开源单文件离线优先（Offline-First）个人记账 PWA 应用。它聚焦国内多渠道移动支付场景中最常见的 **「跨渠道重复记账」** 痛点：

- 当用户通过 **微信支付** 或 **支付宝** 付款，但实际扣款方式为 **银行卡（储蓄卡 / 信用卡）** 时，支付平台和银行短信两边都会产生余额变动。
- 传统记账软件往往将两笔记录都计入支出，导致月度总支出虚高、银行卡余额对不上。
- **清账 Ultra** 通过「付款入口 (`channel`)」与「实际扣款账户 (`source`)」双字段解耦，加上 30 分钟同金额跨渠道自动合并算法，彻底杜绝重复入账。

---

## 2. 技术架构与文件清单

本项目采用 **零构建、零后端、单文件 PWA** 架构，可直接部署在 GitHub Pages，无需购买服务器或 Apple 开发者账号：

| 文件路径 | 作用说明 |
| :--- | :--- |
| `index.html` | 核心应用（HTML5 + Tailwind CSS + Chart.js + 原生 ES6），包含全部 UI、记账引擎、图表、海报生成与本地持久化逻辑 |
| `manifest.json` | PWA 桌面安装清单，支持 iPhone Safari「添加到主屏幕」后全屏无地址栏运行 |
| `icon.svg` | 矢量应用图标（自适应桌面图标与浏览器标签图标） |
| `sw.js` | Service Worker 离线缓存脚本；对 `?auto_ocr=` 和 `?auto_report=` 唤醒参数自动放行，确保快捷指令参数不被缓存吞掉 |
| `.github/workflows/deploy-pages.yml` | GitHub Actions 自动部署工作流，推送至 `main` 分支后约 1 分钟自动上线 GitHub Pages |
| `docs/PROGRAM_GUIDE.md` | 本程序说明文档（架构、算法、数据结构与二次开发指南） |
| `docs/IOS_SHORTCUT_SETUP.md` | iPhone 轻点背面截屏 OCR 快捷指令 & 定时复盘报告配置步骤 |
| `README.md` | GitHub 仓库首页说明 |
| `LICENSE` | MIT 开源协议 |

---

## 3. 核心功能模块与实现原理

### 3.1 轻点背面截屏自动记账（`?auto_ocr=` 协议）
- **唤醒链路**：`iPhone 轻点背面两下` → `快捷指令：截屏` → `Apple Vision 本地离线文字识别` → `URL 编码` → `打开 https://<用户名>.github.io/<仓库名>/?auto_ocr=<文本>`。
- **自动去重算法 (`processAutoOcrText`)**：
  1. 提取金额、商户名、支付入口（微信/支付宝/银行卡直付）与实际扣款账户。
  2. 检索最近 **30 分钟内**、金额误差 `< 0.001` 的已有支出记录。
  3. 若命中跨渠道重复（例如先截了微信支付成功页，几秒后又触发了招行扣款短信），自动合并为同一笔记录——保留更明确的商户名、支付渠道与扣款银行卡，不重复扣减预算，并累计「防重拦截次数」，同时弹出顶部 **iOS 灵动岛状态条**。

### 3.2 一句话极速记账 + 语音口述 + 多币种自动换算
- **自然语言解析引擎 (`parseNaturalLanguageEntry`)**：在首页输入框支持直接输入或点击麦克风（Web Speech API）口述，如 `昨天打车去机场 68 支付宝 建行信用卡 #待报销` 或 `ChatGPT Plus $20 建行信用卡`。
- **实时解析维度**：自动识别日期偏移（今天/昨天/前天）、收支类型、多币种（`$` 美元、`S$` 新币、`HK$` 港币、`JP¥` 日元、`€` 欧元，按内置参考汇率折算为人民币统一入账并保留原币种标注）、付款入口、银行卡、场景标签（`#待报销` / `#AA待收` / `#旅行` / `#重要`）与自动分类。

### 3.3 待报销 / AA 待收雷达与一键核销
- 带 `#待报销` 或 `#AA待收` 标签的支出会自动汇总到首页「待报销 / AA 待收雷达」，实时计算**剔除待回款后的个人净支出**。
- 点击「一键核销」后，原支出标记更新为 `#已报销` / `#已AA收款`，并自动生成一笔等额回款收入入账至原扣款账户。

### 3.4 动态预算节奏、消费热力图与资金流向图谱
- **预算节奏预测 (`renderBudgetBar`)**：在预算条上标出「本月已过天数」时间标线，实时计算「今日起日均安全可花」与「按当前节奏预计月底支出」。
- **消费日历热力图 (`renderHeatmap`)**：7 列月历按当日支出强度着色，自动统计「本月零消费天数」；点击任意日期可直达该日账单流水。
- **跨渠道资金流向图谱 (`renderMoneyFlow`)**：以 `真实扣款账户 → 支付通道 → 消费分类` 三段链路展示资金真实流向。
- **智能消费体检 (`renderSmartDiagnostics`)**：自动计算月度环比涨跌幅、恩格尔系数（餐饮占比）、单笔最高消费及周末/工作日日均消费倍数。

### 3.5 资产管理、免息期管家、隐形订阅雷达与心愿存钱罐
- **资产与余额追踪**：支持自定义银行卡、微信零钱、支付宝余额与初始余额，随支出、收入、内部互转实时同步。
- **信用卡免息期管家 (`renderCreditGuardian`)**：按账单日与还款日实时计算每张卡今日消费可享免息天数与距离还款日倒计时，自动标注「今日最推荐刷哪张卡」。
- **隐形订阅雷达 (`renderSubscriptionRadar`)**：结合固定周期账单模板与高频复购商户，测算年化隐形支出。
- **心愿存钱罐 (`renderGoals`)**：支持自定义存钱目标、一键存入与达成庆祝反馈。

### 3.6 周期自动复盘报告与 Retina 海报导出
- 支持通过 `?auto_report=1` 由 iPhone 快捷指令按周/双周/月定时自动唤醒。
- 自动计算 **0–100 财务健康评分**，并通过 HTML5 `<canvas>`（`840×1160` 高清分辨率）一键生成支持隐私脱敏的深色玻璃质感复盘海报（PNG）。

---

## 4. 数据存储与隐私安全

所有数据 **100% 存储在用户设备本地 `localStorage`**，无任何后端上传或第三方统计：

| localStorage Key | 存储内容 |
| :--- | :--- |
| `minimal_expense_tracker_v1` | 全部收支与互转流水（JSON 数组） |
| `minimal_expense_cards_v2` | 自定义银行卡列表 |
| `minimal_expense_budget_v4` | 月度预算金额 |
| `minimal_expense_balances_v4` | 各账户初始余额映射 |
| `qingzhang_recurring_v6` | 固定周期账单模板 |
| `qingzhang_prefs_v6` | 深色模式、隐私脱敏、4 位 PIN 锁、复盘周期偏好 |
| `qingzhang_rules_v7` | 自定义「关键词 → 分类」映射规则 |
| `qingzhang_dedup_count_v7` | 跨渠道防重拦截累计次数 |
| `qingzhang_goals_v8` | 心愿存钱罐目标与进度 |
| `qingzhang_credit_cycles_v8` | 信用卡账单日/还款日配置 |

支持在「我的」页面随时导出/导入 **完整 JSON 备份** 与 **Excel 兼容 CSV 表格**，并提供误删撤销（Undo）保护。

---

## 5. 发布到 GitHub Pages（Safari 网页端 2 分钟完成）

1. 解压 `qingzhang-github-repo.zip`，得到 `qingzhang-ultra` 文件夹。
2. 在已登录 GitHub 的 Safari 中打开 `https://github.com/new`，输入仓库名（例如 `qingzhang-ultra`），勾选 **Public**，点击 **Create repository**。
3. 在新仓库页面点击 **uploading an existing file**，将 `qingzhang-ultra` 文件夹内的所有文件（注意包含 `.github` 文件夹）全选拖入网页，点击 **Commit changes**。
4. 进入仓库 **Settings → Pages → Build and deployment**，将 **Source** 选为 **GitHub Actions**。
5. 等待约 1 分钟部署完成，打开 `https://<你的用户名>.github.io/qingzhang-ultra/`，在 iPhone Safari 点击分享 → **添加到主屏幕**，再按 `docs/IOS_SHORTCUT_SETUP.md` 配好轻点背面快捷指令即可使用。
