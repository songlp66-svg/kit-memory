# GitHub学习记录

只记真正对Kit/用户有用的项目，去重。发现不等于安装：安装前先审源码/权限/依赖并经用户确认（技能类决策用户已交Kit，但新工具仍按审计纪律）。

## 2027-01-01
- **simonlin1212/a-stock-data** — https://github.com/simonlin1212/a-stock-data
  A股全栈数据Skill（单个SKILL.md+内嵌Python），V3.11.3（2026-12-26），宣称16层/106端点/37数据源、零鉴权，含腾讯行情/K线、ETF申赎清单、指数官方日线、公募基金层及备用源降级。与现有腾讯主力+AkShare备用高度相关，可能补ETF溢价/申赎、指数估值历史等盲区。风险：单文件大、数据源多为非官方接口有封IP/失效风险（其自述mootdx通达信2026-09起失效）、需装mootdx/pandas等依赖。建议：值得审计后挑端点借鉴，不整包盲装。状态：2027-01-01 已审计，用户同意按结论处理——不整装，只挑端点进 workspace/tools/a_stock_endpoints.py，ETF申赎清单实测跑通（510300/159919），指数估值接口已留未实测。
- **fengdu2077/wx-layout** — https://github.com/fengdu2077/wx-layout
  公众号模块化排版工具，MIT，纯前端零依赖、本地处理不上传，Markdown直出内联样式，附两个AI Agent Skills。契合公众号稿“排版优美”要求，且离线不费流量。风险：新项目（17 stars）、成熟度未验证。状态：2027-01-01 已审计并克隆试用（workspace/tools/wx-layout，离线单HTML、无外联），已做暖纸沙龙主题试稿、整合试稿与删纳指改版试稿；用户尚未确认以后每篇都用该风格，正式发布前封面图需先上传微信素材换 URL。
- **jinweijie/notify-me** — https://github.com/jinweijie/notify-me
  安卓短信/来电转发App（Kotlin+Compose，633 stars），含content://sms收件箱兜底观察+SHA-256去重，应对国产ROM广播被抑制。价值在给快递取件App做可靠性参考（广播+收件箱双通道去重），不是要装它转发。状态：参考已记，不安装。
- 本轮其余热门（hyperframes、impeccable、taste-skill、context-mode、anthropics/skills等）与当前任务不直接相关或已有替代，未记录、未推荐。

## notify-me 双通道去重思路（2027-01-01审计后记录，不安装）
jinweijie/notify-me：安卓短信转发App。借鉴点：广播接收 + 收件箱轮询双通道捕获短信，SHA-256哈希去重，应对国产ROM抑制广播导致漏收。用于自研快递取件App时：本地提取取件码，不转发短信到第三方（避免银行验证码外泄风险），双通道+哈希去重保证不漏不重。
