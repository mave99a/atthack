# Cloud Connected Car (CCC)

Cloud Connected Car (CCC) 是在 2013 年 AT&T 开发者黑客松期间构建的概念性车载应用原型。该应用通过整合 Google 日历、AT&T 短信与语音服务以及通用汽车 (GM) 车载 API，为驾驶者提供行程提醒、导航以及与联系人实时沟通的体验。

- **作者**：Robert Mao & Haitao Li
- **活动**：AT&T Hackathon, Las Vegas (Jan 4~7, 2013)

## 快速开始

1. 确保你拥有 GM Remote App 开发环境及其 JavaScript 库 (`GMLIB`)。
2. 克隆或下载此项目，并在 GM 开发工具中导入。
3. 更新 `basic.js` 中的 Google 与 AT&T OAuth 令牌、目标手机号等配置。
4. 在模拟器或实际车机中加载应用，确认能够访问 Google 与 AT&T 的外部服务。

> ⚠️ 演示代码中包含的 OAuth Token 已过期，仅用于说明。实际部署时需要替换并实现安全的凭证管理。

## 文档

详细的项目说明、架构、配置与测试指南请参阅 [docs/PROJECT_DOCUMENTATION.md](docs/PROJECT_DOCUMENTATION.md)。

## 目录结构

```
├── Config.xml            # GM 应用配置
├── Icon.png              # 应用图标
├── README.md             # 项目概览（当前文件）
├── basic.css             # UI 样式
├── basic.js              # 应用核心逻辑
├── index.html            # 主界面
├── jquery-1.8.3.min.js   # jQuery 库
├── jstemplate.js         # 轻量模板引擎
├── messagesent.wav       # 发送短信提示音
├── newmessage.wav        # 收到短信提示音
└── docs/                 # 项目文档
    └── PROJECT_DOCUMENTATION.md
```

## 许可

本仓库未附带明确的开源许可，如需在生产环境中使用，请联系原作者或依据活动相关条款处理。

