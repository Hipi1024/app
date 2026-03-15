# 在线客服 Android APP

WebView包装APP，打开即用，自动加载 `https://tomwk.shop/mobile/index.html`

---

## 🚀 方法一：GitHub云端构建（最简单，无需安装任何软件）

### 步骤：

1. **注册GitHub账号**（如果没有）：https://github.com/signup

2. **创建新仓库**：
   - 打开 https://github.com/new
   - 仓库名随便填，比如 `chat-app`
   - 选 **Public**（免费用Actions）
   - 点 **Create repository**

3. **上传项目文件**：
   - 在仓库页面点 **uploading an existing file**
   - 把 `android-project` 文件夹里的**所有文件和文件夹**拖进去
   - 点 **Commit changes**

4. **等待自动构建**：
   - 点击仓库顶部的 **Actions** 标签
   - 会看到一个正在运行的构建任务（黄色圆圈）
   - 等它变成绿色✅（大约3-5分钟）

5. **下载APK**：
   - 点击已完成的构建任务
   - 在页面底部 **Artifacts** 区域
   - 点击 `chat-app-debug` 下载
   - 解压得到 `app-debug.apk`

6. **发布给用户**：
   - 把 `app-debug.apk` 重命名为 `chat-app.apk`
   - 上传到服务器的 `/mobile/` 目录
   - 用户访问 `https://tomwk.shop/mobile/download.html` 即可下载

---

## 🔧 方法二：本地构建（需要安装Android Studio）

### 环境要求：
- Android Studio（https://developer.android.com/studio）
- JDK 17

### 步骤：
1. 用Android Studio打开 `android-project` 文件夹
2. 等待Gradle同步完成
3. 菜单 → Build → Build Bundle(s) / APK(s) → Build APK(s)
4. APK在 `app/build/outputs/apk/debug/app-debug.apk`

---

## ⚙️ 修改域名

如果需要更换域名，修改以下文件：

**文件：** `app/src/main/java/com/kefu/chat/MainActivity.java`
```java
// 第23行
private static final String CHAT_URL = "https://你的新域名/mobile/index.html";
```

**文件：** `app/src/main/java/com/kefu/chat/MainActivity.java`
```java
// 第62行 - shouldOverrideUrlLoading 中的域名检查
if (!url.contains("你的新域名")) {
```

修改后重新构建APK即可。

---

## 📱 APP功能

- ✅ 全屏沉浸式体验
- ✅ 聊天消息收发
- ✅ 图片上传/选择
- ✅ 网络断开自动提示
- ✅ 返回键：先网页后退，双击退出
- ✅ 外部链接用浏览器打开
- ✅ 支持Android 5.0+
