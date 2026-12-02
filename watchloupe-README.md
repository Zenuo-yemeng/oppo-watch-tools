# 屏幕放大镜（WatchLoupe）· OPPO Watch 3

给手表用的放大工具，两条路线都做了：

| 方式 | 原理 | 适合 |
|---|---|---|
| **无障碍放大镜（推荐）** | 无障碍服务 \`takeScreenshot()\` 截图，全屏显示并可 2–6 倍缩放/拖动/刷新 | 看小字、二维码、地图、设置项；不改变系统，随时关 |
| **系统级缩放（Shizuku）** | 通过 Shizuku 以 shell 身份改 \`wm size\` / \`font_scale\` | 想整体把界面/字体变大；会影响所有 App，需手动还原 |

- 包名：\`com.dsh.watchloupe\`，APK 约 53KB，纯 Java
- 目标：Android 11 / API 30（OWW212）

## 使用方法

### 1. 无障碍放大镜（可操作）

1. 设置 → 无障碍 → **屏幕放大镜** → 开启
2. 屏幕上会出现一个 34px 的小「放大」悬浮球（可拖动，长按隐藏）
3. 点它 → 全屏放大当前画面：
   - **轻点画面**：把这次点击"注回"到下面的 App（可以直接操作放大的画面）
   - **浏览模式（默认）**：单指拖动 = 平移放大画面
   - **滑动模式**：单指拖动 = 向下面的 App 注入滑动（用来滚动列表）
   - **倍数**：2.5× / 4× / 5.5× 循环
   - **刷新**：重新截一张
   - **关闭**：退出
4. 放大后每次点击/滑动会自动刷新画面（约 0.5 秒），能在放大状态下继续操作 App

> 这是"截图放大"：每次操作后重新截一张，刷新约 1 秒/次，不是实时视频；
> 但点击、滚动会真实作用到下面的 App。

### 2. 系统级缩放 / 字体（需要 Shizuku）

主界面按钮：

- **1.25× / 1.5× / 2×**：改 \`wm density\`（原密度 × 比例），整个系统界面按比例放大（所有 App 都会变）
  > 这块表的 ROM **禁止 \`wm size\`**（会报 "forbidden to modify the resolution!"），所以改用 density；
  > 2× 时部分界面可能排版拥挤，随时用「还原」恢复。
- **字体 1.0 / 1.2 / 1.4**：改系统 \`font_scale\`，只影响字体
- **三击放大：开/关**：控制系统无障碍功能「三击屏幕放大」（\`accessibility_display_magnification_enabled\`），关掉后三击屏幕不再触发系统缩放；需要 Shizuku 权限。注意：这是**系统**的放大快捷方式，和上面的无障碍放大镜不是一个东西。
- **还原显示与字体**：\`wm size reset\` + \`font_scale 1.0\`

首次使用会请求 Shizuku 权限，无障碍服务会自动点「始终允许」，也可以手点。

> 系统缩放会持久保存在系统设置里，**记得用完点还原**。如果界面乱到点不到按钮，用 adb 救：
> \`\`\`bash
> adb shell wm density 100
> adb shell settings put system font_scale 1.0
> \`\`\`
> （这台表默认 density override 是 100；App 里也保存了原密度，点「还原显示与字体」会自动恢复）

## 安装

\`\`\`bash
adb install -r dist/watchloupe.apk
# 开无障碍（会追加，不清掉原有服务）
adb shell settings put secure enabled_accessibility_services \
  "\$(adb shell settings get secure enabled_accessibility_services | tr -d '\\r'):com.dsh.watchloupe/com.dsh.watchloupe.LoupeAccessibilityService"
adb shell settings put secure accessibility_enabled 1
adb shell am start -n com.dsh.watchloupe/.MainActivity
\`\`\`

详细步骤（Shizuku 启动、排错、卸载）见 [INSTALL.md](INSTALL.md)。

## 源码结构

\`\`\`
app/
  AndroidManifest.xml
  res/xml/accessibility_service_config.xml   canTakeScreenshot + 读窗口 + 手势
  java/com/dsh/watchloupe/
    LoupeAccessibilityService.java  截图、悬浮按钮、放大镜窗口
    MagnifierOverlay.java           全屏放大镜 UI（刷新/倍数/自动/关闭）
    ZoomView.java                   拖动/双指缩放/双击倍率
    ShizukuShell.java               Shizuku newProcess 执行 wm size/settings
    PermissionAutoClick.java        自动点 Shizuku 授权框
    MainActivity.java               主界面（放大镜入口 + 系统缩放/字体）
    Prefs.java
build.sh                            复用 watchrec/toolchain 的工具链构建
\`\`\`

构建：\`bash build.sh\`（工具链取自 \`../watchrec/toolchain\`，可用 \`LOUPE_TOOLCHAIN_ENV\` 覆盖）。
这是和「手表录屏」同一个工具链（aapt1 + javac + d8 + apksigner + Shizuku jar），不需要 Gradle。

## 已知限制

- 放大镜是截屏式（约 1 秒刷新一次），不是实时视频；每次点击/滑动后会自动刷新
- 真正的实时跟手放大需要 Shizuku + screenrecord 视频解码，工程量较大，尚未实现
- 自动刷新时为了不截到自己，每帧会短暂隐藏放大层，可能有轻微闪烁
- 系统放大（wm density）会让部分 App 排版拥挤/错乱，务必用还原按钮或 adb 恢复；2× 最明显
- 悬浮按钮和放大镜是 accessibility overlay，不占普通悬浮窗权限
- 需要 Android 11+（takeScreenshot API）

## 卸载

\`\`\`bash
adb shell settings put secure accessibility_enabled 0
adb uninstall com.dsh.watchloupe
\`\`\`

## 真机验证（2026-12-02，OWW212）

- 无障碍放大镜：34px 悬浮球 → 全屏放大 2.5×/4×/5.5×，拖动平移、刷新、关闭正常；
  截图时自动隐藏放大层与悬浮按钮（放大画面里不会截到自己）；
  轻点放大画面会把点击注入下面的 App（实测可通过放大画面触发 App 按钮），滑动模式可注入滚动
- Shizuku 权限弹窗可自动点「始终允许」
- 系统放大：1.5×（density 150）、2×（density 200）实测生效，点「还原」恢复 density 100；
  字体 1.4 实测生效并恢复 1.0
- 发现并适配：本 ROM 禁止 \`wm size\`，所以系统放大改用 \`wm density\`
- 三击放大开关（2026-12-02 加）：调用 \`settings put secure accessibility_display_magnification_enabled 1/0\`，实测开→1、关→0，\`dumpsys accessibility\` 同步变化