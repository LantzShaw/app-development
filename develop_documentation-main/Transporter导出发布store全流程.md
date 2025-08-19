# Transporter 导出发布 App Store 全流程指南

## 1. 准备工作

### 1.1 环境准备

- [下载安装 Transporter](https://apps.apple.com/cn/app/transporter/id1450874784?mt=12)
  > 请确保您的 Mac 系统满足运行要求

### 1.2 账号准备

- [登录 App Store Connect 后台添加账户](https://appstoreconnect.apple.com/access/users)
  > 登录界面预览：
  >
  > ![App Store Connect 用户界面](./pic/1.jpg)

## 2. 打包准备

### 2.1 Xcode 打包配置

1. **配置 Provisioning Profile**

   > ![配置 Provisioning Profile](./pic/4.jpg)
   >
   > ⚠️ 注意：这里的 App Store Profile 需要在 iOS 开发者后台生成
   >
   > ![Profile 配置示例](./pic/5.jpg)

2. **打包步骤**
   - 执行 Archive 打包
   - 选择导出 IPA 文件：
     - 路径：Distribute App → Custom → App Store Connect → Export
       > ⚠️ 重要提示：需要确保以下条件：
       >
       > - iOS Distribution 证书已安装到本地
       > - App Store Profile 已正确配置
       >
       > ![导出配置](./pic/6.jpg)
