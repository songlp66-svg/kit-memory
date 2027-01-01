# AI 模型与免费算力账号（截至 2027-01-01）

细节来源：2026-12-30 用户消息、Kit 实测与浏览器任务报告，记录于 2026-12-30 至 2027-01-01。所有 API Key 均存安全存储，原文不在此记录。

## 已接入并实测的模型（“牛马大厦”员工）
- Google Gemini：已连接，Gemini CLI 0.74.1 在 ~/workspace/tools/gemini-cli/；默认模型 gemini-3.1-flash-lite（免费 Key 用默认模型超时）；免费版有每日请求上限。
- Groq：已连接并实测成功，免费额度约每模型 100 次/天。
- 智谱 GLM：2026-12-31 已接入并实测回复正常，GLM-4-Flash 作长期免费备用，供豆包、千问免费额度到期后使用。
- 豆包（火山方舟）：已接入并实测对话正常；用户完成火山引擎实名认证后开通 6 个模型：Doubao-Seed-2.2-turbo、Doubao-Seed-2.1-lite、Doubao-Seed-2.1-pro、Doubao-Seed-Evolving（各 50 万 token 免费额度）、Doubao-Seedance-1.0-pro-fast（生视频，200 万 token 免费）、Doubao-Seedream-5.5（生图，无免费额度、按量计费，Kit 不擅自调用）。Seedance-2.6 因需预留 200 元余额未开通，未充值未绑卡。“安心体验自动暂停”未能开启，免费额度用完后可能按量计费，调用需克制。新人大礼包用户决定后续再领、只领纯免费的，截至 2026-12-30 未领取。2026-12-31 复测 API 成功，helper 默认模型已修正为 doubao-seed-2-2-turbo-261215（旧模型会报错），豆包与千问的 connector.yaml 已补齐；同日用户把火山引擎账号密码填入安全存储并修改账号安全设置后登录成功，确认火山方舟没有每日签到入口、新用户每模型50万免费推理 token 已领取（Doubao-Seed-2.2-Turbo 剩491,929/500,000），豆包每日签到任务已按用户要求删除；用户明确拒绝授权协作奖励计划（要求授权采集调用数据），不要授权。这来自 2026-12-31 定时任务报告，记录于 2026-12-31。
- 千问（阿里云百炼）：已注册、完成个人实名认证，Key 存安全存储并实测调用 qwen3.8-flash 成功。免费额度 46 个模型生效中，绝大多数每模型 100 万 tokens、到期 2027-03-31，含 qwen4-max、qwen3.8-max/flash 及 deepseek、glm、kimi 等第三方模型；未充值未绑卡。千问系列无需另行激活，部分第三方及生图生视频模型可能需在模型广场开通；免费额度用完后会计费，调用需克制。
- Claude：用户明确取消接入。微软 Copilot：个人版无开放免费 API、Muse 无连接器，未接入。

## 免费算力 / 云账号
- Kaggle：账号 lupingsong（kaggle.com/lupingsong），手机号验证完成，GPU T4 x2 与 TPU v5e-8 可选；新账号限制加速器运行，Qwen2.5-7B 4bit 推理脚本在 ~/workspace/kaggle/ai_inference_qwen.py（重试安排见 MEMORY.md Commitments）。2026-12-30 用户修改了 Google 账号密码并更新安全卡片，随后成功登录 Kaggle，密码原文未在聊天中提供。
- Google Colab：已用 Google 账号登录验证，新建 Notebook 分配 Tesla T4、CUDA 可用（内存 12.67GB、磁盘 112.64GB，免费版未订阅）；用户决定不在 Colab 先跑 Qwen，仍等 Kaggle 周一重试，Colab 作备用。
- Lightning AI：已注册（用户名 songlp66、组织 songlp66-org），用沙特手机号验证，Free 套餐未绑卡；有免费 CPU Studio（scratch-studio-devbox）和 10GB 存储，但免费 GPU credits 为 0，GPU 按量付费，不充值或绑卡不能用 GPU。
- 甲骨文云 Oracle Cloud：用户想开 Always Free 的 2 台 AMD 小机器，自述尚无账号；因表示没有信用卡、只有沙特 stc bank，信用卡验证无法进行，账号和机器均未开通，主区域未选定，替代方案未选定。
- Adaption Labs：用户要求用其推荐链接、以邮箱（不用 Google 一键登录）、国家选 United States 注册，密码由用户通过安全输入卡填写，并授权 Kit 取验证链接在同一浏览器打开；注册因 Cloudflare 真人验证反复失败未完成，账号是否已创建无法确认，用户已要求暂时停止，恢复时从真人验证那步继续。
- AkShare 1.21.3：Kit 实测无需注册或 Key 可直接调用；东方财富数据源对 Kit 当前网络 IP 限流，新浪数据源正常，作行情备用源（见下）。

- 高德地图：2026-12-31 完成注册、Web 服务 Key 录入安全存储并实测成功（custom.amap，查林州坐标正常）；国内查地点、路线、距离和周边可直接使用。

## 待接入
- NVIDIA（build.nvidia.com）免费 API：2026-12-31 用户决定接入；据 Kit 2027-01-01 报告，接入提醒与安全填入链接已于当天上午6点（当地时间）发出，等待用户注册并填入 Key 后实测，截至当时尚未确认注册、填 Key 或接入成功。Kit 此前说明其为 OpenAI 兼容格式、约40请求/分钟、含 Llama/DeepSeek/Qwen 等模型，注册可能要手机号验证；2027-01-01 报告注明模型数与限额未从官方页确认、以账号页面为准。
- AgentKey：2026-12-31 已按用户要求删除（从未填 Key、未真正连接），以后不再提接入。Obscura 评估后先不安装，等批量抓取需求真正出现再考虑。

## 到期处理规则（2026-12-31用户定）
豆包/千问免费额度到期后：不删除连接，归档待激活，日常不显示、不调用；用户说激活再启用。

## 行情数据源（2026-12-31实测择优）
腾讯行情 qt.gtimg.cn 为主力：免费免key，A股ETF实时价+五档、纳指100(usNDX)均通。AkShare新浪源备用。mootdx连不上、efinance东财被限、Yahoo不通。
