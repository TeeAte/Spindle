<img src="spindle-icon.png" alt="Spindle 应用图标" width="96" height="96">

# Spindle

简体中文 | [English](README.en.md)

**面向实体光驱的 macOS 原生工具。** 在一个窗口里查看光驱和盘片信息、刻录镜像、提取数据、播放和抓取音频 CD，并校验读写结果。

[下载最新版 Spindle.dmg](https://github.com/TeeAte/Spindle/releases/latest/download/Spindle.dmg) · [查看发布记录](https://github.com/TeeAte/Spindle/releases)

v2.5 适用于搭载 Apple 芯片、运行 macOS 14 Sonoma 或更高版本的 Mac。打开 DMG，将 Spindle 拖入「应用程序」即可安装。界面支持简体中文和英文，具体功能取决于光驱和盘片。

## 功能

| 功能 | 说明 |
| --- | --- |
| 光驱概览 | 查看连接方式、固件、缓存、MMC Profile 和 Feature，以及光驱报告的读写速度。 |
| 介质信息 | 查看 CD、DVD 或 BD 的介质类型、MID、容量、轨道和区段。不同命令报告的容量会分别保留。 |
| 文件刻录 | 添加文件或文件夹，设置卷标和同名冲突处理方式，查看容量估算。可先准备镜像，支持时也可直接写入。 |
| 可擦写光盘 | 支持对兼容的 CD-RW、DVD±RW 进行快速擦除或完整擦除。快速擦除可能保留原始数据扇区。 |
| 音频刻录 | 排列音轨、选择倍速，可选写入后校验和成功后弹出。 |
| 镜像刻录 | 支持 ISO、UDF、IMG、CDR、未加密的单文件 DMG、2048 字节对齐的数据镜像及部分 CD BIN/CUE。启动前显示容量检查结果，支持时可执行模拟写入。 |
| 数据提取与校验 | 提取完整数据区或指定 LBA 范围，生成 ISO、IMG 或 CD RAW BIN/CUE。支持 SHA-256、MD5 和逐扇区比对。 |
| 音频 CD | 支持边读边播、换曲和进度跳转，以及单轨 WAV 或整碟 WAV/CUE、FLAC/CUE、BIN/CUE。可通过 MusicBrainz 或 GnuDB 查询专辑曲目并选择封面。 |
| 性能与日志 | 查看读写进度、速率曲线和任务日志，支持导出 JSON、CSV 和文本日志。 |
| 访达与光驱 | 接管或重新挂载当前光盘，也可清理桌面残留的空刻录文件夹。 |

## 使用

1. 连接光驱并插入盘片，在「概览」或「介质信息」查看识别结果。
2. 若访达占用光盘，使用「接管」卸载，或点「重载」卸载后重新检测。完成后可在「光驱」菜单中重新挂载。
3. 播放音频 CD 时，点击曲目旁的播放按钮。抓轨时，在底部选择保存位置，再点「开始抓轨」。
4. 刻录前检查镜像大小、目标盘片和写入方式。如果当前光驱和介质支持，可以先执行模拟写入。

## 工具与权限

启动和普通刷新优先使用 macOS 的 IORegistry 和 `drutil`。系统能识别光盘时，无需安装 cdrtools 即可查看介质类型、容量、写速和系统报告的轨道信息。普通刷新不会主动卸载光盘。

默认的「系统优先」模式使用 macOS 自带的 `hdiutil` 在支持的空白 CD 和 DVD 上刻录整盘镜像或文件。系统能准确识别光驱和盘片时，这两类任务无需安装 cdrtools。也可以将整张数据盘提取为压缩 DMG 并校验。

音频、CUE、直接写入、多区段和已写入的 DVD+RW 直接覆写使用 `cdrecord`。系统识别失败时，应用会在确认刻录前检查备用引擎，写入开始后不会换引擎重试。读取详细 MMC 信息可能临时卸载光盘。如需高级刻录选项，可在「设置」中选择「兼容模式」。

| 工具 | 用途 |
| --- | --- |
| cdrtools | 使用 `cdrecord`、`readcd`、`mkisofs` 和 `cdda2wav` 查询介质、刻录或提取。 |
| cdrdao / toc2cue | 提取 CD RAW 并转换 CUE。 |
| ffmpeg | 转换音频、编码 FLAC 和嵌入封面。 |
| macOS 系统工具 | 使用 `drutil`、`diskutil` 和 IORegistry 识别光驱、卸载或挂载介质。 |

应用启用 Hardened Runtime，关闭 App Sandbox。访问桌面或控制访达时，macOS 可能请求授权。系统明确拒绝卸载权限时，应用会请求管理员授权。

## 兼容性

- 读写倍速按 CD、DVD 或 BD 标注；无盘时标注等效单位。速率可能由固件报告或根据进度估算。
- ISO 和 IMG 导出保存数据扇区。CD RAW BIN/CUE 提取保存 2352 字节扇区，不含子通道数据。
- CD BIN/CUE 刻录支持单个同目录 BIN 和受支持的轨道布局。刻录需要空白介质。
- 厂商专用 PI/PIF、抖动测试和 AccurateRip 校验暂未实现。
- 桌面清理会直接将符合条件的空刻录文件夹移入废纸篓。可在「活动与日志」查看移入和跳过的数量。
- 原生刻录和 DVD+RW 覆写仍属实验性功能。使用 PLDS DVD+-RW DC-8A2SH 光驱搭配 RITEK 004 DVD+RW，已实测通过 4× 刻录、回读校验、直接覆写和快速擦除。其他光驱与盘片组合的表现可能不同。

本仓库提供使用说明和[安装包下载](https://github.com/TeeAte/Spindle/releases)。源码和 Xcode 工程暂未公开。
