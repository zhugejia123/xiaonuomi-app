# 小糯米 App - 安卓打包指南

## 📱 项目说明

本项目使用 **Capacitor** 将HTML原型打包成原生安卓App。

- **项目位置**: `C:\Users\31209\WorkBuddy\2026-06-09-20-55-52\xiaonuomi-app\`
- **Web内容**: `www/index.html` (已复制您的原型)
- **安卓项目**: `android/` 目录

---

## 🛠️ 环境准备

### 1. 安装 Java Development Kit (JDK) 11+

下载并安装 JDK 11 或更高版本：
- 推荐：Oracle JDK 或 OpenJDK
- 下载地址：https://www.oracle.com/java/technologies/downloads/

验证安装：
\`\`\`bash
java -version
\`\`\`

### 2. 安装 Android Studio

下载并安装 Android Studio（包含 Android SDK）：
- 下载地址：https://developer.android.com/studio

安装时选择：
- ✅ Android SDK
- ✅ Android SDK Platform
- ✅ Android Virtual Device

### 3. 配置环境变量

设置 `ANDROID_HOME` 环境变量：
- 变量名：`ANDROID_HOME`
- 变量值：`C:\Users\你的用户名\AppData\Local\Android\Sdk`

添加到 PATH：
\`\`\`
%ANDROID_HOME%\platform-tools
%ANDROID_HOME%\tools
\`\`\`

---

## 🚀 构建 APK 步骤

### 方法一：使用 Android Studio（推荐，适合新手）

1. **打开项目**
   - 启动 Android Studio
   - 选择 "Open an existing Android Studio project"
   - 选择目录：`C:\Users\31209\WorkBuddy\2026-06-09-20-55-52\xiaonuomi-app\android\`

2. **等待 Gradle 同步**
   - Android Studio 会自动下载依赖并同步项目
   - 这可能需要几分钟

3. **连接安卓手机**
   - 用 USB 线连接手机到电脑
   - 在手机上启用"开发者选项"和"USB 调试"
   - 手机上会弹出"允许 USB 调试"对话框，点击"允许"

4. **运行应用**
   - 点击 Android Studio 工具栏上的 "Run" 按钮（绿色三角形）
   - 选择您的手机设备
   - 应用会自动安装并运行在手机上

5. **生成 APK 文件**
   - 菜单栏：Build → Build Bundle(s) / APK(s) → Build APK(s)
   - 生成的 APK 位置：`android\app\build\outputs\apk\debug\app-debug.apk`

---

### 方法二：使用命令行（适合高级用户）

1. **打开终端**，进入项目目录：
   \`\`\`bash
   cd C:\Users\31209\WorkBuddy\2026-06-09-20-55-52\xiaonuomi-app\android
   \`\`\`

2. **构建 Debug APK**：
   \`\`\`bash
   ./gradlew assembleDebug
   \`\`\`
   
   生成的 APK：`android\app\build\outputs\apk\debug\app-debug.apk`

3. **构建 Release APK**（用于发布到应用商店）：
   \`\`\`bash
   ./gradlew assembleRelease
   \`\`\`
   
   生成的 APK：`android\app\build\outputs\apk\release\app-release.apk`
   
   ⚠️ **注意**：Release APK 需要签名。首次构建会提示创建签名密钥。

---

## 🎨 自定义应用图标和启动画面

### 1. 替换应用图标

当前项目使用的是 Capacitor 默认图标。替换为您的"小糯米"图标：

**步骤**：

1. 准备不同尺寸的 PNG 图标文件：
   - `mipmap-hdpi/ic_launcher.png` (36x36)
   - `mipmap-mdpi/ic_launcher.png` (48x48)
   - `mipmap-hdpi/ic_launcher.png` (72x72)
   - `mipmap-xhdpi/ic_launcher.png` (96x96)
   - `mipmap-xxhdpi/ic_launcher.png` (144x144)
   - `mipmap-xxxhdpi/ic_launcher.png` (192x192)

2. 同样的文件，命名为 `ic_launcher_round.png`（圆形图标）

3. 复制到目录：
   \`\`\`
   C:\Users\31209\WorkBuddy\2026-06-09-20-55-52\xiaonuomi-app\android\app\src\main\res\mipmap-*/
   \`\`\`

**快速生成图标**：
- 打开 `generate-icons.html`（项目根目录）
- 点击"生成所有图标"
- 右键保存每个尺寸的图标
- 或使用在线工具：https://appicon.co/ （上传您的 `icon.svg`）

---

### 2. 配置启动画面（Splash Screen）

启动画面在 `capacitor.config.json` 中配置：

\`\`\`json
{
  "appId": "com.xiaonuomi.app",
  "appName": "小糯米",
  "webDir": "www",
  "plugins": {
    "SplashScreen": {
      "launchShowDuration": 3000,
      "launchAutoHide": true,
      "backgroundColor": "#F1F8E9",
      "androidScaleType": "CENTER_CROP",
      "splashImgeEndScaleType": "CENTER_CROP",
      "showSpinner": false
    }
  }
}
\`\`\`

**自定义启动画面图片**：

1. 准备 `splash.png` 图片（推荐尺寸：1080x1920）
2. 放到目录：
   \`\`\`
   android/app/src/main/res/drawable/splash.png
   \`\`\`
3. 修改 `capacitor.config.json`：
   \`\`\`json
   "SplashScreen": {
     "launchShowDuration": 3000,
     "splashImgeEndScaleType": "CENTER_CROP"
   }
   \`\`\`

---

## 📲 在手机上安装和测试

### 方法一：通过 Android Studio 直接运行（开发阶段）

1. 连接手机（启用 USB 调试）
2. 在 Android Studio 中点击 "Run"
3. 应用会自动安装并启动

### 方法二：安装 APK 文件（分享给他人）

1. 将 `app-debug.apk` 文件复制到手机
2. 在手机上点击 APK 文件
3. 如果提示"禁止安装未知来源应用"，去设置中允许
4. 安装完成，点击"打开"

### 方法三：发布到应用商店（正式版）

1. 构建 Release APK 或 AAB（Android App Bundle）
2. 注册 Google Play 开发者账号（$25 一次性费用）
3. 上传 AAB 文件到 Google Play Console
4. 填写应用信息、截图、隐私政策等
5. 提交审核（通常需要 1-3 天）

---

## 🔌 添加原生功能（相机、通讯录等）

Capacitor 支持调用原生功能。以下是常用插件：

### 安装插件

\`\`\`bash
cd C:\Users\31209\WorkBuddy\2026-06-09-20-55-52\xiaonuomi-app

# 相机
npm install @capacitor/camera
npx cap sync

# 通讯录
npm install @capacitor/contacts
npx cap sync

# 本地通知
npm install @capacitor/local-notifications
npx cap sync

# 分享
npm install @capacitor/share
npx cap sync

# 文件系统
npm install @capacitor/filesystem
npx cap sync

# 网络状态
npm install @capacitor/network
npx cap sync
\`\`\`

### 在代码中使用

在 `www/index.html` 中添加：

\`\`\`html
<script>
// 调用相机
async function takePicture() {
  const image = await Capacitor.Plugins.Camera.getPhoto({
    quality: 90,
    allowEditing: true,
    resultType: 'base64'
  });
  console.log(image.base64String);
}

// 读取通讯录
async function getContacts() {
  const { contacts } = await Capacitor.Plugins.Contacts.getContacts();
  console.log(contacts);
}

// 发送本地通知
async function sendNotification() {
  await Capacitor.Plugins.LocalNotifications.schedule({
    notifications: [{
      title: "小糯米提醒",
      body: "宝宝该喂奶啦！",
      id: 1,
      schedule: { at: new Date(Date.now() + 1000 * 60) }
    }]
  });
}
</script>
\`\`\`

---

## 🐛 常见问题

### 1. Gradle 构建失败："Could not resolve..."

**原因**：网络问题或 Gradle 版本不兼容

**解决**：
- 检查网络连接（可能需要翻墙）
- 修改 `android/gradle/wrapper/gradle-wrapper.properties` 中的 Gradle 版本

### 2. 手机无法识别："No devices connected"

**原因**：USB 调试未启用或驱动未安装

**解决**：
- 手机上：设置 → 关于手机 → 连续点击"版本号"7次 → 返回 → 开发者选项 → 启用 USB 调试
- 电脑上：安装手机驱动（华为、小米等官网有下载）

### 3. 应用启动时白屏

**原因**：WebView 未加载完成或资源路径错误

**解决**：
- 检查 `capacitor.config.json` 中的 `webDir` 是否正确
- 确保 `www/index.html` 存在
- 在 Android Studio 中查看 Logcat 日志

### 4. 构建 Release APK 时提示"Keystore was tampered with..."

**原因**：签名密钥问题

**解决**：
- 首次构建会提示创建密钥，记住密码和密钥库路径
- 或手动创建密钥：
  \`\`\`bash
  keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
  \`\`\`

---

## 📦 项目文件结构

\`\`\`
xiaonuomi-app/
├── www/                    # Web 内容（HTML、CSS、JS）
│   ├── index.html          # 您的小糯米原型
│   ├── manifest.json       # PWA 配置
│   └── icon.svg           # 应用图标（SVG）
├── android/               # 安卓原生项目
│   ├── app/
│   │   ├── src/main/
│   │   │   ├── java/      # Java 代码
│   │   │   ├── res/       # 资源（图标、布局等）
│   │   │   └── AndroidManifest.xml
│   │   └── build.gradle
│   └── gradlew            # Gradle 构建脚本
├── capacitor.config.json   # Capacitor 配置
├── package.json           # npm 配置
└── generate-icons.html    # 图标生成工具
\`\`\`

---

## 🎯 下一步

1. **在您的电脑上安装 Android Studio**
2. **打开项目**：`xiaonuomi-app/android/`
3. **连接手机**：启用 USB 调试
4. **点击 Run**：应用会自动安装到手机
5. **测试功能**：检查所有页面和功能是否正常
6. **自定义图标**：替换 `mipmap-*/ic_launcher.png`
7. **构建正式版**：Build → Generate Signed Bundle / APK

---

## 💡 提示

- **开发阶段**：使用 Debug APK（无需签名，可快速安装测试）
- **发布阶段**：使用 Release APK 或 AAB（需要签名，可上传到应用商店）
- **真机测试**：比模拟器更快更准确
- **日志查看**：Android Studio 的 Logcat 窗口可查看应用日志

---

## 📞 需要帮助？

如果遇到问题，请提供：
1. 错误信息截图
2. 执行的命令
3. 项目目录结构

祝构建顺利！🎉
