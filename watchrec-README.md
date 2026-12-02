# 手表录屏（WatchRec）· OPPO Watch 3

在 OPPO Watch 3（OWW212，ColorOS Watch / Android 11 / API 30）上直接录屏，不投屏、不需要电脑陪跑、不需要 root。
两种录制引擎都已在真机验证：

| 模式 | 技术 | 实测 | 时长限制 | 声音 |
|---|---|---|---|---|
| **流畅（默认）** | Shizuku（shell 身份）+ 系统 \`screenrecord\` | **38–58fps**（画面动起来时） | 自动分段续录，合成单文件 | 无（ROM 限制） |
| 兼容 | 无障碍服务 \`takeScreenshot()\` 逐帧截图 | 约 1–2fps（静态画面） | 不限 | 无 |

> MediaProjection（系统投屏）在这块手表的 ColorOS 上**不可用**：系统里没有
> \`com.android.systemui/.media.MediaProjectionPermissionActivity\`，任何 App 调
> \`createScreenCaptureIntent()\` 都会 ActivityNotFound。已在真机确认，所以没走这条路。

- 包名：\`com.dsh.watchrec\`，APK 约 65 KB，纯 Java / 无 native so（手表是 armeabi-v7a 32 位也能装）
- 产物：\`dist/watchrec.apk\`（versionName 1.1）

## 已经在这台手表上验证过

- 安装、启动、两种模式录制、停止、自动存相册 \`/sdcard/Movies/WatchRec/\` 全部通过
- 流畅模式实测：**884 帧 / 23.1 秒 ≈ 38.2fps**（连续滑动画面）；权限弹窗动画那段 **152 帧 / 2.6 秒 ≈ 58.7fps**
- Shizuku 权限弹窗可被无障碍服务自动点掉（"始终允许"）
- 兼容模式实测：约 1fps（6 秒 5–7 帧），但文件有效、时间轴真实
- 手表原有的无障碍服务（W3 截图服务、MyGesture）都保留着

详细测试数据见 [TEST-REPORT.md](TEST-REPORT.md)。

## 快速开始

### 1. 安装

\`\`\`bash
adb install -r dist/watchrec.apk
\`\`\`

### 2. 开启无障碍服务（两个用途：自动点 Shizuku 授权框 + 兼容模式录屏）

手表：设置 → 无障碍 → 手表录屏 → 开启；或用 adb：

\`\`\`bash
adb shell settings put secure enabled_accessibility_services \
    "\$(adb shell settings get secure enabled_accessibility_services | tr -d '\\r'):com.dsh.watchrec/com.dsh.watchrec.RecorderAccessibilityService"
adb shell settings put secure accessibility_enabled 1
\`\`\`

（脚本版：\`bash tools/control.sh enable\`，会追加而不是覆盖。）

### 3. 确保 Shizuku 在运行

流畅模式依赖手表上的 **Shizuku**（本机已装 13.6，当前在跑）。手表重启后 Shizuku 不会自启，
用手机/电脑 adb 按 Shizuku App 里「通过 ADB 启动」的提示执行一次即可（不同版本命令不同，
App 里会给出当前版本需要的命令）。

### 4. 录制

打开「手表录屏」→「开始录制」：

- 首次会弹 Shizuku 授权框（"要允许手表录屏使用 Shizuku 吗？"），App 会自动点「始终允许」，你也可以手点
- 之后点一下开始、再点一下停止；也可以点右上角悬浮 REC 按钮
- 停止后自动存到相册 \`Movies/WatchRec\`，原始文件在
  \`/sdcard/Android/data/com.dsh.watchrec/files/Movies/WatchRec/\`

也可以用 adb 控制：

\`\`\`bash
adb shell am start -n com.dsh.watchrec/.MainActivity --es start_mode smooth   # 流畅模式开录
adb shell am start -n com.dsh.watchrec/.MainActivity --es start_mode accessibility # 兼容模式
adb shell am broadcast -a com.dsh.watchrec.TOGGLE -n com.dsh.watchrec/.ToggleReceiver --es token watchrec
\`\`\`

### 设置（App 内）

- **方式**：流畅（Shizuku）/ 兼容（无障碍截图）
- **画质**：省电 0.5× / 标准 0.75× / 高清 1.0×（编码尺寸 + 码率）
- **悬浮**：右上角 REC 按钮显示/隐藏（点按开停，可拖动，长按隐藏）
- **常亮**：录制时保持屏幕常亮（无障碍覆盖层实现）
- **存相册**：是否复制一份到 Movies/WatchRec

## 技术实现

\`\`\`
app/
  AndroidManifest.xml                    无障碍服务 / ShizukuProvider / 广播 / 磁贴
  res/xml/accessibility_service_config.xml  canTakeScreenshot + canRetrieveWindowContent + canPerformGestures
  java/com/dsh/watchrec/
    RecorderAccessibilityService.java    无障碍服务：悬浮按钮、常亮层、自动点授权框
    ShizukuRecorder.java                流畅模式：Shizuku binder -> IShizukuService.newProcess -> screenrecord
    Recorder.java                       兼容模式：takeScreenshot -> MediaCodec(H.264) -> MediaMuxer
    YuvUtil.java                        ARGB -> YUV420（NV12/I420/Flexible）
    RecordingManager.java               双引擎状态机、通知、统计
    ShizukuBridge.java                  Shizuku 权限/可用性封装
    PermissionAutoClick.java            自动点 Shizuku 授权框（只在刚请求后的 20 秒窗口内生效）
    FloatingRecordButton.java           悬浮按钮（TYPE_ACCESSIBILITY_OVERLAY，无需悬浮窗权限）
    OutputStore.java                    MediaStore 发布（MediaStore 自带 pending 流程）
    MainActivity.java                   372x430 小屏 UI（按像素排版）
    Prefs.java / ToggleReceiver.java / RecordingTileService.java
toolchain/                               本机构建工具链（aapt1 + javac + d8 + apksigner，无 Gradle）
  shizuku/                               Shizuku 13.1.5 的 api/provider/aidl/shared jar
build.sh                                 一键构建（含 Shizuku 依赖）
dist/watchrec.apk                        产物
\`\`\`

关键点：

1. **流畅模式**：Shizuku 13 公开 API 已删掉 \`newProcess\`，而它的 UserService 在你这块表上会被 OPPO
   的 SelfStartController 拦（"Forbid ... bind service from ContentProvider"）。所以这里直接用 Shizuku binder
   调 \`IShizukuService.newProcess()\`（AIDL 在 Shizuku 的 aidl jar 里，服务端 13.6 仍保留），以 shell 身份跑
   \`/system/bin/screenrecord\`，再通过 \`kill -INT <pid>\` 让它正常收尾写 moov。
2. 文件由 shell 创建，所以 start 后/stop 时会 \`chmod 666\`，否则应用进程读不了、无法发布到相册。
3. 兼容模式就是原来的无障碍截图链路；帧率是系统截图管道的硬上限。
4. 自动点授权框：无障碍服务在收到 Shizuku 的权限 Activity 窗口事件后，按文本找「始终允许/允许」并点击，
   只在刚发起权限请求的 20 秒窗口内工作，失败会退回让用户手点。

## 限制

- 流畅模式单段 180 秒（\`screenrecord\` 原生限制）已由 App 自动分段续录并合成；分段接缝处可能有极小的空档。
- 无音轨：本机 ROM 限制第三方录音/内录，App 只录画面（麦克风默认关）。
- 分段接缝处可能有极小的空档（实测 3 段合成单文件时长 18.6s，无明显异常）。
- **没有声音**：\`screenrecord\` 与无障碍截图都不采集音频（要录麦克风需要额外 AudioRecord + 合轨）。
- **流畅模式依赖 Shizuku**：手表重启后要用 adb 重新启动 Shizuku；Shizuku 被系统杀掉时录制会失败并提示。
- 静止画面帧很少（屏幕不更新就没有新帧），画面一动就恢复 30–60fps；视频时长始终真实。
- ColorOS 的省电/自启动策略可能在强停应用后关闭无障碍服务，需要重新打开（App 会提示）。
- 调试签名，自用可以，不要分发上架。

## 构建

\`\`\`bash
bash build.sh     # 输出 dist/watchrec.apk，自动 apksigner verify + aapt dump badging
\`\`\`

工具链环境变量在 \`toolchain/env.sh\`（apt 原生 aapt/zipalign、platform-33 android.jar、build-tools 34 的
d8.jar/apksigner.jar、debug.keystore），Shizuku 依赖在 \`toolchain/shizuku/*.jar\`。换机器重建见
\`toolchain/PIPELINE.md\`。

## 卸载

\`\`\`bash
adb shell settings put secure accessibility_enabled 0      # 先关无障碍（或保留其它服务单独处理）
adb uninstall com.dsh.watchrec
adb shell rm -rf /sdcard/Android/data/com.dsh.watchrec /sdcard/Movies/WatchRec
\`\`\`