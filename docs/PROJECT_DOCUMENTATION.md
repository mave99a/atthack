# Cloud Connected Car (CCC) Documentation

## 1. 项目概述
Cloud Connected Car (CCC) 是一个为 2013 年 AT&T 开发者黑客松构建的概念性车载应用。应用运行在通用汽车 (GM) 的远程信息处理平台上，旨在结合 Google 日历、AT&T 短信 API 以及 GM 车载接口，为驾驶者提供出行日程提醒与与联系人保持沟通的体验。

核心目标包括：

- 自动同步用户的 Google 日历事件以获取目的地和行程时间。
- 根据车辆当前位置与目的地距离，自动或手动向联系人发送短信更新。
- 与 GM 提供的导航、语音、电话等 API 集成，提供车规级体验。

## 2. 功能列表
| 模块 | 功能 | 所属文件 |
| ---- | ---- | -------- |
| 日程同步 | 通过 Google Calendar API 获取接下来 24 小时内的事件，并在首页以卡片形式展示 | `basic.js` 中的 `getGoogleCalenderItem`、`handleEvents` |
| 目的地设定 | 用户点击事件时调用 GM 导航接口 `gm.nav.setDestination` 设定目的地 | `basic.js` 中的点击事件处理器 |
| 路程监控 | 订阅 `gm.info.watchPosition` 获取车辆实时位置，计算至目的地距离与预估到达时间 | `basic.js` 中的 `init`, `calcDistance`, `time2dest` |
| 自动短信提醒 | 根据预设的通知阈值（1/5 英里）通过 AT&T SMS API 发送状态更新 | `basic.js` 中的 `sendSMS`、`notificationDistances` |
| 手动消息 | 提供按钮让驾驶者主动推送 “将在路上/将迟到/即将到达” 等预设短信 | `basic.js` 中对应按钮事件 |
| 位置分享 | 点击按钮时附带车辆当前位置地图链接 | `getCurrentLocation`, `getMapUrl` |
| 短信回执播报 | 轮询 AT&T SMS 收件箱，展示来信并调用语音播报 | `sendSMS` 内部的轮询逻辑、`speak`, `playSound` |
| 语音合成 | 调用 AT&T Speech Alpha API 将文字转换为音频播放 | `basic.js` 中的 `speak`, `playSound` |
| UI 展示 | 使用 `index.html`、`basic.css` 构建车载友好的 UI | `index.html`, `basic.css` |

## 3. 系统架构概览

```
┌────────────────────────────────────────────────────────┐
│                        浏览器/车机                      │
│                                                        │
│  index.html  ─┐                                         │
│               ▼                                         │
│          basic.js        ┌───────────┐                 │
│            │             │GM 平台 APIs│                 │
│            │             │(nav/info/ │                 │
│            │             │phone/voice)│                │
│            │             └───────────┘                 │
│            │                                             │
│            │ REST 请求                                   │
│            ▼                                             │
│   外部服务 (Google Calendar, Google Maps, AT&T SMS,      │
│            AT&T Speech)                                 │
└────────────────────────────────────────────────────────┘
```

- 前端：纯 HTML/CSS/JavaScript，依赖 jQuery 和一个轻量级模板库 `jstemplate.js`。
- 设备集成：借助 GM 提供的 `gm.*` 命名空间 API 与车载硬件交互。
- 外部服务：Google Calendar 用于事件，Google Maps Geocoding 与静态地图 URL 提供位置信息，AT&T SMS API 用于消息收发，AT&T Speech Alpha API 用于文本转语音。

## 4. 运行环境与依赖

| 组件 | 说明 |
| ---- | ---- |
| GM 开发环境 | 需要 GM Remote App 开发工具链 (包含 `GMLIB` JavaScript 库)。`index.html` 中引用的 `GMLIB` 资源需由 GM SDK 提供。 |
| Google APIs | 需要有效的 Google API 项目以及 OAuth 凭证，用于 Calendar 与 URL Shortener（现已弃用，可改为 Firebase Dynamic Links）。 |
| AT&T Developer Program | 需要注册并申请 SMS API 与 Speech API 的访问令牌。示例代码中包含过期的演示令牌，部署时必须替换。 |
| 浏览器支持 | 开发阶段可在支持 GM SDK 的 WebView 或 Chrome 中运行，语音部分依赖 `webkitAudioContext`。 |

## 5. 配置指南

1. **GM 配置**：
   - 修改 `Config.xml` 中的 `AppID`、`FriendlyName` 等字段以匹配你的 GM 开发者账号。
   - 确保 `MainURL` 指向你的入口 HTML。
2. **Google OAuth**：
   - 使用 OAuth 2.0 Playground 或自建流程获取 `access_token` 与 `refresh_token`。
   - 将 `GOOGLE_APP_ID`、`GOOGLE_OATH_TOKEN` 等常量更新为有效值，并实现定时刷新令牌逻辑。
3. **AT&T SMS/Speech**：
   - 替换 `ATT_OAUTH_TOKEN`、`speak` 方法中 URL 参数的 `access_token`。
   - 如使用生产环境，需实现 OAuth 认证流程而非硬编码令牌。
4. **联系人号码**：
   - 更新 `recipient` 为目标联系人的电话号码（E.164 格式）。
5. **通知阈值**：
   - 调整 `notificationDistances` 数组满足业务需求，可通过 UI 勾选框动态控制。

## 6. 部署与运行

1. 在 GM 开发环境中导入本项目（例如 GM App Framework）。
2. 将外部依赖 (`GMLIB`, `jquery-1.8.3.min.js`, Google Maps script) 保证可访问。
3. 启动车辆或模拟器，加载应用。
4. 登录与授权流程需在应用外提前完成（例如在桌面浏览器获取 OAuth Token 并写入配置）。

## 7. 用户操作流程

1. 应用启动时通过 Google Calendar 拉取事件列表。
2. 用户点击即将进行的预约，应用会：
   - 设定车辆导航目的地。
   - 切换到行程监控界面，展示距离与预计时间。
3. 驾驶过程中应用自动跟踪位置并在接近目的地时推送短信。
4. 用户可随时使用按钮发送预设信息、共享定位或拨打电话。
5. 收到回复短信后，界面会弹出提示并播放语音播报。

## 8. 代码结构

```
├── index.html            # 主界面和模板定义
├── basic.js              # 应用核心逻辑与 API 调用
├── basic.css             # UI 样式
├── jstemplate.js         # 轻量模板引擎
├── jquery-1.8.3.min.js   # jQuery 库
├── Config.xml            # GM 应用配置
├── messagesent.wav       # 发送短信提示音
├── newmessage.wav        # 收到短信提示音
├── Icon.png              # 应用图标
└── DemoApps/             # 附带的示例或原型
    ├── HelloData/        # GM SDK 示例：数据接口
    └── Map/              # GM SDK 示例：地图展示
```

## 9. 关键接口说明

### 9.1 GM 平台接口
- `gm.system.init()`：由 GM SDK 提供的初始化方法，确保车载环境准备就绪。
- `gm.info.watchPosition(success, error, options)`：订阅车辆位置变化，返回度量单位为毫秒级角秒，需要除以 `(3600 * 1000)` 转换为度。
- `gm.nav.setDestination(success, error, destination)`：设置车载导航目的地。
- `gm.phone.dialPhoneNumber(success, error, options)`：发起语音电话。

### 9.2 外部 REST API
- **Google Calendar**：`GET https://www.googleapis.com/calendar/v3/calendars/primary/events`，需包含 `Authorization: Bearer <token>`。
- **Google Geocoding**：通过 `google.maps.Geocoder` 组件在前端完成。
- **AT&T SMS Outbox**：`POST https://api.att.com/rest/sms/2/messaging/outbox`，参数 `Address`, `Message`。
- **AT&T SMS Inbox**：`GET https://api.att.com/rest/sms/2/messaging/inbox?RegistrationID=<id>` 用于轮询回复。
- **AT&T Speech Alpha**：`POST https://api.foundry.att.com/a1/speechalpha/texttospeech`，请求体为纯文本，响应为音频数据。

## 10. 安全与合规
- 切勿在版本库中提交真实的 OAuth Token、电话号码等敏感数据。建议将它们提取到外部配置或环境变量。
- 对于生产环境需遵守各 API 的速率限制和隐私政策，确保短信提醒获得用户授权。
- 轮询短信收件箱可替换为 Webhook 或事件推送以减少资源消耗。

## 11. 测试建议
- 在 GM 模拟器中验证位置 API 是否正常返回，并模拟不同的行驶轨迹。
- 使用假数据或沙箱环境测试 AT&T SMS 发送/接收流程。
- 检查不同分辨率下的 UI 表现，确保按钮足够大且适合车机操作。
- 验证网络异常、Token 失效等情况的错误处理，并提供用户提示。

## 12. 已知限制与改进方向
- OAuth Token 目前为硬编码示例，缺乏自动刷新与安全存储。
- 轮询短信接口存在延迟与效率问题，可引入推送或更短轮询周期。
- 未提供多语言支持及无障碍增强。
- 事件地点缺失时未提供兜底策略，可以提示用户手动输入。

## 13. 参考资源
- [AT&T Developer Program](https://developer.att.com/)
- [Google Calendar API](https://developers.google.com/calendar)
- [Google Maps Geocoding](https://developers.google.com/maps/documentation/geocoding)
- GM SDK 文档（需通过开发者计划获取）

