# 安装 / 启动 / 排错（OPPO Watch 3）

## 0. 前置

- 手表 OWW212，ColorOS Watch（Android 11 / API 30）
- 能连 adb（USB 或无线调试）
- 流畅模式需要手表上装有 **Shizuku** 并处于运行状态（本机已是 13.6，当前在跑）

## 1. 安装 APK

\`\`\`bash
adb devices
adb install -r dist/watchrec.apk
\`\`\`

安装失败处理：

| 报错 | 处理 |
|---|---|
| \`INSTALL_FAILED_OLDER_SDK\` | 系统低于 Android 11，只能走别的方案 |
| \`INSTALL_FAILED_VERSION_DOWNGRADE\` | 先 \`adb uninstall com.dsh.watchrec\` |
| \`INSTALL_FAILED_VERIFICATION_FAILURE\` | \`adb shell settings put global verifier_verify_adb_installs 0\` 后重试 |
| \`INSTALL_FAILED_INVALID_APK\` / \`PARSE_FAILED_NO_CERTIFICATES\` | APK 传输损坏，重新 \`adb push\` / 重下 |

## 2. 开启无障碍服务（自动点 Shizuku 授权框 + 兼容模式）

手表：设置 → 无障碍 → 已下载的应用 → 手表录屏 → 开启。

或者用 adb（会追加，不清掉原有的服务）：

\`\`\`bash
bash tools/control.sh enable
# 等价于：
adb shell settings put secure enabled_accessibility_services \
  "\$(adb shell settings get secure enabled_accessibility_services | tr -d '\\r'):com.dsh.watchrec/com.dsh.watchrec.RecorderAccessibilityService"
adb shell settings put secure accessibility_enabled 1
\`\`\`

检查：

\`\`\`bash
adb shell dumpsys accessibility | grep -i watchrec
\`\`\`

> 注意：ColorOS 在某些情况下（例如 \`adb shell am force-stop\` 强停、应用更新）会把无障碍服务置为关闭，
> 重新在设置里打开即可。

## 3. 启动/保持 Shizuku

手表重启后 Shizuku 不会自动启动。打开 Shizuku App，按它「通过 ADB 启动」里的当前版本命令执行
（不同版本路径不同，App 里会直接给出；常见形式是

\`\`\`bash
adb shell sh /storage/emulated/0/Android/data/moe.shizuku.privileged.api/start.sh
\`\`\`

）。启动后确认：

\`\`\`bash
adb shell ps -A | grep shizuku_server
\`\`\`

## 4. 第一次录屏

1. 打开「手表录屏」（或 \`adb shell am start -n com.dsh.watchrec/.MainActivity\`）
2. 点「开始录制」
3. 首次会弹 Shizuku 的「要允许手表录屏使用 Shizuku 吗？」→ App 会自动点「始终允许」
   （无障碍没开时请手点）
4. 再点一次「开始录制/停止录制」停止；右上角悬浮按钮也可控制
5. 视频在相册 \`Movies/WatchRec\`；原始文件在
   \`/sdcard/Android/data/com.dsh.watchrec/files/Movies/WatchRec/\`

## 5. adb 控制

\`\`\`bash
bash tools/control.sh install        # 安装
bash tools/control.sh enable         # 开无障碍
bash tools/control.sh disable        # 关无障碍
bash tools/control.sh open           # 打开 App
bash tools/control.sh start          # 开始（用当前保存的模式）
bash tools/control.sh stop
bash tools/control.sh toggle
bash tools/control.sh status         # 看服务/文件
bash tools/control.sh pull           # 拉视频

# 指定模式启动
adb shell am start -n com.dsh.watchrec/.MainActivity --es start_mode smooth
adb shell am start -n com.dsh.watchrec/.MainActivity --es start_mode accessibility
\`\`\`

## 6. 排错

| 现象 | 处理 |
|---|---|
| 提示「Shizuku 未运行」 | 按第 3 步启动 Shizuku；或先切兼容模式（方式：兼容） |
| 提示「还没有 Shizuku 权限」 | 点开始录制，在弹窗里允许（App 会自动点） |
| 提示「拿不到 Shizuku 服务」 | Shizuku 进程被杀/未授权，重启 Shizuku 后重试 |
| 流畅模式录到一半自己停 | 屏幕 180 秒上限到了；或 Shizuku 被杀（看 \`adb logcat -s WatchRec\`） |
| 视频没有声音 | 正常，两种模式都不采集音频 |
| 兼容模式帧率很低 | 正常，系统无障碍截图管道限制（约 1–5fps） |
| 相册里没有 | 检查「存相册」开关；或去原始目录看 |
| 更新后无障碍被关 | 重新打开（ColorOS 行为） |

日志：\`adb logcat -s WatchRec\`、\`adb logcat -s WatchRec\`（ShellUserService 已移除，统一 WatchRec）。

## 7. 卸载

\`\`\`bash
adb shell settings put secure accessibility_enabled 0
adb uninstall com.dsh.watchrec
adb shell rm -rf /sdcard/Android/data/com.dsh.watchrec
\`\`\`
