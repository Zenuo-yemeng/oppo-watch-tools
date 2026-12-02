# 真机验证报告（2026-12-01）

设备：OPPO Watch 3（OWW212），ColorOS Watch / Android 11（API 30），372x430，density override 100，
ABI \`armeabi-v7a,armeabi\`（32 位应用环境），Shizuku 13.6.0（shizuku_server 以 shell 运行）。

## 1. MediaProjection 不可用（已证伪）

\`\`\`
adb shell dumpsys package com.android.systemui | grep MediaProjectionPermissionActivity   # 无输出
adb shell cmd package resolve-activity --brief com.android.systemui/.media.MediaProjectionPermissionActivity
# => No activity found
\`\`\`

现象：调用 \`createScreenCaptureIntent()\` 后 \`startActivityForResult\` 抛
\`ActivityNotFoundException: Unable to find explicit activity class
{com.android.systemui/com.android.systemui.media.MediaProjectionPermissionActivity}\`。
=> 这块表的 ColorOS 砍掉了系统录屏授权 Activity，MediaProjection 路线不可行。

## 2. screenrecord 能力

\`\`\`
adb shell screenrecord --size 372x430 --bit-rate 4M --time-limit 8 --verbose /sdcard/Download/dyn.mp4
# 连续滑动画面时输出: Encoder stopping; recorded 222 frames in 8 seconds  (≈27.8fps)
# 静止充电画面时: recorded 16 frames in 5 seconds（无更新就不出帧）
\`\`\`

## 3. 本 App 流畅模式（Shizuku + screenrecord）

- 权限弹窗自动点击：日志 \`auto accepted shizuku permission dialog\`，随后
  \`screenrecord spawned pid=...\`
- 连续滑动画面：**884 帧 / 23.1 秒 = 38.2fps**
- 权限弹窗动画：**152 帧 / 2.59 秒 = 58.7fps**（手表屏幕约 60Hz）
- 停止后文件自动发布：\`/sdcard/Movies/WatchRec/watchrec_sh_*.mp4\`，可正常解析 moov/时长
- 时钟/进程核对：录制期间 \`ps\` 可见 shell 的 \`screenrecord\`，停止后进程消失

## 4. 兼容模式（无障碍截图）

- 6 秒 / 5 帧（约 0.8fps），画面是静态表盘/UI（帧率取决于画面变化和系统截图管道）
- 文件有效，时长与真实时间一致
- \`takeScreenshot\` 偶发 ERROR_TAKE_SCREENSHOT_INTERVAL_TIME_SHORT 时自动退避重试，不中断

## 5. 结论

- **流畅模式可用且流畅**（屏幕一动就是 30–60fps），依赖 Shizuku 在跑
- 兼容模式作为免 Shizuku 的兜底（帧率低、无时长限制）
- 180 秒单段限制来自 \`screenrecord\`，后续可做自动分段+拼接
- 无声音（两种模式都不采集音频）

## 6. 2026-12-01 09:20 最终验证（v1.2）

### 自动分段 + 合成：通过

- 测试参数：\`segment_sec=8\`（正式默认 180），连续录 22 秒
- 过程日志：\`segment 1 started\` → \`segment timer fired, rotating\` → \`rotating segment 2\` →
  \`segment 2 started\` → \`segment 3 started\`，part_001/002/003 依次生成
- 停止后：\`Mp4Mux.combine\` 把 3 段合成单文件，parts 目录清理
- 结果：单 track 视频，时长 18.61s，57 个 sample，无 \`mp4a\`（本机无音轨），已自动发布到相册
- 之前不切段的原因：\`screenrecord --time-limit\` 只在有画面更新时才检查，静态画面会一直录；
  现改为 App 端定时器主动 SIGINT

### 麦克风音轨：代码已实现，但本机 ROM 封死第三方录音

| 方案 | 结果 |
|---|---|
| 应用进程 AudioRecord（权限已 granted、appops allow） | \`AudioFlinger could not create record track, status: -1\` → \`AudioRecord: permission denied : RECORD_AUDIO\` |
| shell 进程 AudioRecord（app_process，shell 有 RECORD_AUDIO） | start 成功（state=1），但 \`read()\` 一直返回 0 帧（16k/44.1k、MIC/VOICE_RECOGNITION 都试过） |
| MediaRecorder（app_process） | \`libmedia_jni.so android_media_MediaRecorder_native_setup\` 段错误 |
| tinycap + /dev/snd | \`/dev/snd/pcmC0D0c: Permission denied\` |

结论：这块手表的音频策略只允许系统/特权应用录音，sideload 应用无法采集麦克风。
App 已做优雅降级：检测到音轨过小（<20KB）自动丢弃，视频照录；麦克风默认关闭。
要得到声音需要 root（如 SuMyOWW212 临时 root）/系统签名/外接录音设备。

### 交付状态

- 手表上已安装 v1.2 并复测通过：分段合成、发布相册、无障碍模式均正常
- 音轨开关保留，开启时会尝试 shell 录音，失败自动回退为无声视频

## 7. 最终决定（2026-12-01）

用户决定**不做声音**。App 保持视频-only：麦克风开关默认关闭，音轨相关代码保留但不启用。
生产默认参数已写回：\`segment_sec=180\`、\`mic=off\`；手表上已用默认参数复测（6 秒录制正常，单段不切分）。
