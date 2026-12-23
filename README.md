# 清账 Ultra (QingZhang Ultra)

![PWA](https://img.shields.io/badge/PWA-Ready-2563eb)
![Offline First](https://img.shields.io/badge/Data-100%25%20Local-10b981)
![iOS Shortcuts](https://img.shields.io/badge/iPhone-Back%20Tap%20OCR-0f172a)
![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b)

一款专为 iPhone 打造的旗舰级开源多渠道个人记账 PWA，核心解决 **微信支付 / 支付宝 / 银行卡跨渠道重复记账** 痛点，集 **轻点背面截屏自动识别**、**一句话极速记账**、**消费日历热力图**、**跨渠道资金流向图谱**、**待报销/AA 一键核销**、**隐形订阅雷达** 与 **Retina 复盘海报生成** 于一体。

## 亮点特性

- **iPhone 轻点背面自动截屏记账 + 灵动岛反馈**：结合 iOS 快捷指令 + Apple Vision 本地离线 OCR，结账后轻敲手机背面两下即可自动识别入账；30 分钟内同金额跨渠道账单自动合并防重，顶部弹出灵动岛实时状态提示。
- **一句话极速记账栏**：首页直接输入自然语言（如 `昨天打车去机场 68 支付宝 建行卡 #待报销`），实时解析金额、日期、商户、分类、渠道、扣款卡与场景标签，回车 0.5 秒完成入账。
- **待报销 / AA 待收核销雷达**：自动汇总公司待报销与朋友 AA 垫付金额，实时算出剔除待回款后的真实净支出，收款后点击「一键核销」自动生成回款入账。
- **动态预算节奏 & 安全日均额度**：结合本月已过天数，在预算条上标出时间进度线，实时给出「今日起日均安全可花」与「按当前节奏月底预计支出」。
- **消费日历热力图 & 跨渠道资金流向图谱**：7 列消费热力图自动统计「零消费天数」，点击任意一天直达当日明细；资金流向图谱直观呈现 `真实扣款账户 → 支付通道 → 消费分类` 的完整路径。
- **隐形订阅雷达 & 年化拿铁因子**：综合固定周期账单与高频复购商户，自动测算年化隐形开销。
- **财务健康评分卡 & Retina 海报导出 (PNG)**：周期复盘报告自动给出 0–100 财务健康评分，一键生成高清深色玻璃质感复盘海报图，支持隐私脱敏分享。
- **100% 本地隐私与开源部署**：无后端服务器、无登录、无广告，内置 4 位 PIN 锁与 JSON/CSV 备份，推送仓库即可通过 GitHub Actions 免费自动部署到 GitHub Pages。

## 5 分钟部署与 iPhone 配置

1. 将本仓库文件推送到你的 GitHub 仓库，在 **Settings → Pages → Source** 中选择 **GitHub Actions**。
2. 等待约 1 分钟获取专属 HTTPS 链接，用 iPhone Safari 打开并「添加到主屏幕」。
3. 按 [`docs/IOS_SHORTCUT_SETUP.md`](./docs/IOS_SHORTCUT_SETUP.md) 配置 4 步快捷指令并绑定「轻点背面两下」。

## 完整文档

- 📘 [完整程序说明文档（架构、算法与数据结构）](./docs/PROGRAM_GUIDE.md)
- 📱 [iPhone 轻点背面截屏记账 & 定时报告配置指南](./docs/IOS_SHORTCUT_SETUP.md)

## 开源协议

[MIT License](./LICENSE)
