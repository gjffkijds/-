# Pulse 节拍器 · Android

这是现有 Pulse 节拍器网页的 **Capacitor 9 Android 封装**，不是 Electron，也不是浏览器快捷方式。

应用 ID：`com.pulse.metronome`  
版本：`1.0.0`  
最低系统：Android 8.0（API 26）

## 已完成的移动端适配

- **Capacitor 9 + Android 原生壳**：本地 WebView 加载打包后的网页资源，离线可用
- **原生震动**：`@capacitor/haptics`，在重音/中音和击拍时触发；WebView 震动作为降级
- **Android 返回键**：优先关闭弹窗 → 暂停播放 → 结束并记录当前练习 → 退出
- **切后台自动暂停**：通过 `@capacitor/app` 的 `appStateChange`，避免练习时长误计
- **屏幕常亮**：`MainActivity` 使用 `FLAG_KEEP_SCREEN_ON`，练习时屏幕不会自动熄灭
- **全面屏安全区**：`viewport-fit=cover` + `env(safe-area-inset-*)` + Android edge-to-edge 适配
- **深色状态栏**：透明状态栏/导航栏，浅色系统图标
- **Android 12 启动画面**：深色背景 + Pulse 图标
- **自适应图标**：前景/背景分离，适配圆形、圆角方形等启动器
- **原生导出**：预设 JSON 与练习 CSV 通过 `@capacitor/filesystem` + `@capacitor/share` 写入缓存并打开系统分享面板，可保存到文件或发送
- **本地数据**：设置、预设、练习记录保存在 WebView local storage，不上传

## 构建 APK

### 方式一：Android Studio（推荐）

需要安装最新 Android Studio，并安装：

- Android SDK Platform 37
- Android SDK Build-Tools（Android Studio 会提示安装）
- JDK 21（Android Studio 自带）

步骤：

```bash
npm install
npm run sync
npm run open
```

在 Android Studio 中选择 `Build → Build Bundle(s) / APK(s) → Build APK(s)`。

APK 输出：

```
android/app/build/outputs/apk/debug/app-debug.apk
```

连接手机或模拟器后可安装：

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

### 方式二：命令行

需要 JDK 21、Android SDK 37，并设置 `ANDROID_HOME` / `ANDROID_SDK_ROOT`。

```bash
npm install
npm run sync
cd android
gradlew.bat assembleDebug
```

或直接双击项目根目录的 `build-apk.cmd`（会自动检查环境并执行上面的步骤）。

### 方式三：GitHub Actions

仓库内置 `.github/workflows/android.yml`。推送到 GitHub 后：

1. 打开 Actions → **Build Android APK**
2. Run workflow
3. 下载 `pulse-metronome-debug` artifact，里面是 `app-debug.apk`

这是没有本地 Android SDK 时最省事的构建方式。

> 本地当前环境没有 Java/Android SDK，且 Google/Maven/Gradle 下载被网络策略阻断，所以这里不能直接产出 APK 文件；项目已完整配置，具备 Android Studio/CI 构建条件。

## 开发工作流

修改 `../metronome` 里的网页代码后，把资源同步到 Capacitor：

```bash
npm run sync
```

该命令会：

1. 从 `../metronome` 复制运行时资源到 `www/`
2. 调用 `cap sync android`，把 `www/` 复制到 Android `assets/public/` 并更新插件配置

修改网页后请重新执行 `npm run sync`，再构建 APK。

## 目录

```
metronome-android/
├── capacitor.config.json
├── package.json
├── www/                      # Capacitor WebView 加载的网页资源（生成）
├── scripts/
│   ├── copy-web.mjs          # 从 ../metronome 同步网页
│   ├── generate-android-assets.py
│   └── check-android.py
├── android/
│   ├── app/src/main/
│   │   ├── java/com/pulse/metronome/MainActivity.java
│   │   ├── AndroidManifest.xml
│   │   ├── assets/public/    # cap sync 生成
│   │   └── res/              # 图标、启动图、主题
│   ├── variables.gradle
│   └── gradlew.bat
├── build-apk.cmd
└── .github/workflows/android.yml
```

## 网页测试

核心逻辑、音频调度器和 UI 流程测试仍在 `../metronome`：

```bash
cd ../metronome
node tests/core.test.js
node tests/engine.test.js
node tests/app-ui.test.js
```

## 说明

- BPM 10–500，拍组/复拍子、逐拍重音、细分、预备拍、留白、渐进变速、预设和练习统计均复用原网页实现。
- 节拍声音仍由 Web Audio 实时合成，不依赖任何网络或外部音频文件。
- 应用切到后台会自动暂停；返回后按「继续」会重新走预备拍并恢复计时。
- 如果设备上没有 WebView2/现代 WebView（极旧系统），需要先更新 Android System WebView。
