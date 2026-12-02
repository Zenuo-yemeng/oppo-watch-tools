# 安装与排错（屏幕放大镜 / WatchLoupe）

## 1. 安装

\`\`\`bash
adb install -r dist/watchloupe.apk
\`\`\`

## 2. 开启无障碍（放大镜必需）

设置 → 无障碍 → 屏幕放大镜 → 开启；或用 adb（追加，不覆盖原有服务）：

\`\`\`bash
adb shell settings put secure enabled_accessibility_services \
  "\$(adb shell settings get secure enabled_accessibility_services | tr -d '\\r'):com.dsh.watchloupe/com.dsh.watchloupe.LoupeAccessibilityService"
adb shell settings put secure accessibility_enabled 1
\`\`\`

检查：

\`\`\`bash
adb shell dumpsys accessibility | grep -i watchloupe
\`\`\`

> ColorOS 在强停应用/更新后可能把无障碍关掉，重新打开即可。

## 3. Shizuku（只做系统缩放/字体时需要）

手表重启后 Shizuku 不会自启。打开 Shizuku App，按「通过 ADB 启动」里当前版本的命令执行一次；
确认：\`adb shell ps -A | grep shizuku_server\`。

首次点缩放按钮会弹 Shizuku 授权框（"要允许屏幕放大镜使用 Shizuku 吗？"），
无障碍服务会自动点「始终允许」，也可以手点。

## 4. 测试清单

1. 开无障碍 → 小悬浮球出现 → 点开放大镜 → 画面放大、能拖动、点画面能操作下面的 App
2. 关闭放大镜 → 回到桌面
3. （可选）点 1.5× → 系统界面变大 → 点「还原显示与字体」恢复
4. 重启后：无障碍若被关需重开；Shizuku 需重新启动

## 5. 救砖 / 还原

如果系统缩放/字体改坏到点不到界面：

\`\`\`bash
adb shell wm density 100
adb shell settings put system font_scale 1.0
\`\`\`

## 6. 排错

| 现象 | 处理 |
|---|---|
| 点「打开放大镜」提示先开无障碍 | 按第 2 步开启服务（设置里或 adb） |
| 放大镜黑屏/提示截图失败 | 无障碍截图被系统限制，先确认服务开启；重启服务再试 |
| 画面不更新 | 点「刷新」；或开「自动」（约 1.3 秒一帧） |
| 缩放按钮提示 Shizuku 未运行 | 按第 3 步启动 Shizuku |
| 缩放后界面乱了 | 点「还原显示与字体」；不行用第 5 步 adb 救（wm density 100） |
| 悬浮按钮不见了 | App 里把「悬浮」打开 |

日志：\`adb logcat -s WatchLoupe\`

## 7. 卸载

\`\`\`bash
adb shell settings put secure accessibility_enabled 0
adb uninstall com.dsh.watchloupe
\`\`\`