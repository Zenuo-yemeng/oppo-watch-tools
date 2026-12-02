# OPPO Watch 3 小工具（watchloupe / watchrec）

针对 OPPO Watch 3（OWW212，ColorOS Watch / Android 11 / API 30）的两个自用小工具，纯 Java、免 Gradle 构建、免 root。

## 1. watchloupe —— 屏幕放大镜

- 无障碍截图放大（全屏 2.5×/4×/5.5×），可拖动平移、刷新
- **放大后可直接操作**：轻点放大画面 = 点击下面的 App；「滑动」模式下拖动 = 滚动列表
- 34px 小悬浮球，可拖动
- 三击放大开关：主界面一键开/关系统无障碍「三击屏幕放大」（需要 Shizuku）
- Shizuku 系统级放大：`wm density`（本 ROM 禁止 `wm size`）+ 字体 `font_scale`，一键还原
- 文件：`watchloupe.apk`、`watchloupe-src.zip`、`watchloupe-README.md`、`watchloupe-INSTALL.md`

## 2. watchrec —— 无障碍/Shizuku 录屏

- 流畅模式：Shizuku + 系统 `screenrecord`，约 38–58fps，自动 180 秒分段并合成单文件
- 兼容模式：无障碍截图录屏，约 1–2fps，不限时长
- 实测这块表 MediaProjection 被 ROM 阉割、第三方麦克风/内录被音频策略封锁（详见 TEST-REPORT）
- 文件：`watchrec.apk`、`watchrec-src.zip`、`watchrec-README.md`、`watchrec-INSTALL.md`、`watchrec-TEST-REPORT.md`

## 构建

两个项目都使用免 Gradle 的 aarch64 构建管线（aapt1 + javac + d8 + apksigner，Shizuku jar 依赖）。
详见各自 README / INSTALL。
