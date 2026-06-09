AiLuLu APK Share
<div align="center">
<p align="center">
<b>轻量开源 APK 共享分发仓库，解决平台恶意文件拦截，快速生成下载链接</b>
</p>
</div>
📌 项目介绍
AiLuLu 是一套面向安卓开发者的 APK 共享分发方案，专门解决 Gitee/Git 平台直接上传 APK 提示 malicious file detected and rejected 拦截问题。
✅ 支持压缩包中转分发，零流水线即可分享安装包
✅ 内置 Gitee Go CI/CD 自动构建 Release 签名包，规避上传安检
✅ 配套静态下载页面 + 二维码下载，对外友好分发
✅ 基于 Git Release 管理多版本安装包，留存历史下载地址
✅ 轻量化、无后端，仅靠代码托管平台 Pages 做分发中转
⚠️ 合规提示
本项目仅用于分发本人自主开发、拥有完整版权的安卓应用；禁止上传破解、盗版、窃取隐私、劫持类 APK，违规使用后果由使用者自行承担。
📂 目录结构
tree
ailulu/
├── .gitee/workflows/    # Gitee Go 流水线自动打包配置
├── pages/               # Gitee Pages 静态下载站点
│   ├── index.html       # 下载主页
│   └── qrcode.html      # 二维码下载页
├── app/                 # Android 项目源码目录
├── README.md            # 项目说明文档
└── build.gradle         # Android 打包配置
⚡ 快速使用两种方案
方案一：ZIP 压缩中转（无需开通流水线，新手首选）
直接上传 APK 会触发平台恶意文件检测，打包压缩后上传即可绕过拦截：
将 release.apk 压缩为 ailulu-v1.0.0.zip
仓库右上角 → 发行版 (Release) → 创建新版本，上传压缩包作为附件
复制附件下载链接，填入 pages/index.html 对外分发
用户下载压缩包后解压得到 APK，开启未知来源权限安装
方案二：Gitee Go 流水线自动构建（彻底避开手动上传拦截）
文件在平台内部编译生成，不走本地文件上传通道，极少触发安全拦截：
进入当前仓库顶部菜单 DevOps / Gitee Go，弹窗点击同意开通
开通即赠送 200 分钟仓库永久构建时长
账号绑定验证手机号后每月自动发放 500 分钟全局免费时长
配置 .gitee/workflows/ci-android.yml 流水线脚本，填入签名信息
Push 代码自动触发流水线，编译输出正式签名 Release APK
构建完成后直接获取 APK 下载直链，自动关联到 Release
🌐 静态分发页面部署（对外分享链接）
新建 pages 分支，将 pages/ 目录下静态页面推送至该分支
仓库服务中开启 Gitee Pages，绑定 pages 分支生成公开网址
修改页面内下载地址为 Release 附件直链，分享页面链接给测试人员
❓ 常见问题 FAQ
1. 上传 APK 报错 malicious file detected and rejected
三种解决方式：
将 APK 打包为 ZIP 压缩包再上传 Release；
使用 Gitee Go 流水线在线编译生成安装包；
精简应用多余敏感权限，使用正式签名重新打包 Release 包。
2. 流水线计费页面全部显示 0 核分
必须进入当前仓库内的 DevOps 页面完成开通，仅全局设置页不会发放时长；
确认账号已绑定并验证大陆手机号；
清除浏览器缓存或无痕模式重新刷新计费页面。
3. 手机无法安装下载的 APK
手机设置开启「允许安装未知来源应用」权限；
优先使用正式签名 Release 包，Debug 调试包更容易被设备拦截。
📄 开源许可
<div align="left">


本项目采用 MIT 开源协议，你可以自由复制、修改、商用源码，保留开源声明即可。
</div>
🤝 支持与交流
如有使用问题，提交仓库 Issues 反馈
欢迎 Star、Fork 本项目，持续优化 APK 分发流程
<div align="center">
⭐ Star us on Gitee · Fork & Improve AiLuLu
</div>
