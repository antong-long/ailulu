<div align="center">

# 📦 AiLuLu APK Share
轻量开源 APK 共享分发仓库，解决 Git 平台 APK 恶意文件拦截问题，一键生成下载链接

<!-- 徽章组 -->






</div>

---

## 📖 项目简介
**AiLuLu** 专为安卓开发者打造的 APK 分发方案，解决 Gitee/Git 平台直接上传 APK 报错 `malicious file detected and rejected` 拦截问题。
### 核心特性
- ✅ ZIP 压缩中转分发，无需流水线，新手零门槛使用
- ✅ Gitee Go CI/CD 流水线在线编译 Release 签名包，规避上传安检
- ✅ 配套静态下载页面，支持版本展示、下载按钮、二维码分发
- ✅ 基于 Git Release 管理多版本安装包，永久留存历史下载链接
- ✅ 纯静态无后端，依托 Gitee Pages 对外提供公开下载地址

> ⚠️ 合规重要声明
> 本工具仅允许分发**本人自主开发、持有完整版权**的安卓应用；
> 严禁上传/分发破解软件、盗版APP、窃取隐私、广告劫持类安装包，违规使用造成的账号处罚、法律责任全部由使用者自行承担。

## 🗂️ 项目目录结构
```tree
ailulu/
├── .gitee/workflows/    # Gitee Go 流水线自动打包配置文件
├── pages/               # Gitee Pages 静态下载站点
│   ├── index.html       # 下载主页
│   └── qrcode.html      # 二维码下载页
├── app/                 # Android 原生项目源码目录
├── README.md            # 项目说明文档（本文件）
└── build.gradle         # Android 打包编译配置
