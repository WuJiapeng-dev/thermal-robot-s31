# 实现状态、架构与验收边界

> 更新：2026-12-17。依据当前 `README.md`、`README_交付说明.md`、`交接说明_给下一个AI.md`、`build_logs/` 与 `报告/` 整理。本次只改文档/日志脱敏，**未移动文件、未改源码/Makefile/固件**。

## 1. 项目定位

PCB 热诊断机器人固件与上位显示工程：ESP32-S31 负责热像采集与热点判定，STM32F103CBT6 负责界面显示与运动控制，两板通过 UART（921600 波特率）交换 JSON 帧。热像模块 MAG160 为厂商私有 USB Bulk 协议（非 UVC）。

## 2. 硬件组成

| 部件 | 型号 | 说明 |
|---|---|---|
| 主控 | ESP32-S31（README 写 ESP32-S31-Function-CoreBoard-1） | 热像读取、热点分析、语音播报、SD 存储、上行链路 |
| 显示/运动 | STM32F103CBT6 | 2.8" ILI9341、按键、蜂鸣器、电机与编码器（`ENABLE_MOTION_DRIVE=0` 默认关闭） |
| 热像模块 | MAG160Core（160×120，USB 私有 Bulk） | 协议常量来源见 `THIRD_PARTY_NOTICES.md` |
| 音频 | README 写“板载 ES8311 + NS4150B” | **待确认板型**：同账号其他仓库实测板型为 CB V1.1 + ES8389；见 `docs/SECURITY_AND_DOC_NOTES.md` |
| 摄像头 | OV2640（可选，DVP） | 当前只做 SCCB 探测，未取图 |

连线：`S31 GPIO46 (TX) → STM32 PA3 (USART2_RX)`、`S31 GPIO37 (RX) ← STM32 PA2 (USART2_TX)`、`GND ↔ GND`。引脚唯一来源：S31 `main/ESP32-S31/main/bsp_pinmap.h`；STM32 `main/STM32F103CBT6/inc/board_config.h`。

## 3. 功能三态

### 已实现（仅编译级证据，未上板）

| 项 | 证据 |
|---|---|
| ESP32-S31 工程编译 | `build_logs/s31_build_07.log`：`Project build complete`，app 分区余 93% |
| STM32 默认固件编译链接（`ENABLE_MOTION_DRIVE=0`） | `build_logs/stm32_build_04_default.log`：0 error / 0 warning；`firmware/STM32F103CBT6/` 已入库 bin/hex/elf/map |
| STM32 运动启用版编译（仅编译） | `build_logs/stm32_build_04_motion.log`：0 error / 0 warning；text 42324 / data 500 / bss 7100 |
| 源码功能块（随固件编译） | S31：`app_thermal.c`、`app_hotspot.c`、`app_calib.c`、`app_storage.c`、`app_tts.c`、`app_link.c`、`app_cloud.c`（默认关）、`app_time.c`、`app_console.c`；STM32：显示、按键、运动、保护、链路 |
| 76 个非空中文字模 | `main/STM32F103CBT6/src/font12.c` |

### 部分实现 / 未实现

| 项 | 状态 | 缺口 |
|---|---|---|
| 温度换算 | **未实现** | `raw_to_celsius()` 返回 `NAN`，帧内温度固定 `-273.0` 哨兵，STM32 显示 `--`；缺黑体标定或原厂 NUC 表 |
| 热点判据 | **待标定** | `HOTSPOT_RAW_DELTA=1500` 是估计值，不是“8℃”换算结果 |
| STM32 中文字模 | **部分** | 76 个非空字模（交付说明内部有 70 vs 76 口径冲突），非完整 500 字库，方向/位序未上屏确认，缺字显示 `?` |
| 绝对定位 / ArUco / 单应矩阵 | **未实现** | 仅支持静态标定表查区域 |
| 可见光采集/上传 | **未实现** | OV2640 只探测未取图；OV5640 与 OV2640 实物待确认 |
| 整机实机验证 | **未做** | **从未烧录运行**；STM32 烧录、外设、整机联调均未做；所有“枚举成功/挂载成功”均为未验证 |
| 运动模块 | **预留** | `ENABLE_MOTION_DRIVE=0`，TB6612 + 编码器代码完整但默认不编入逻辑 |
| WiFi 上传 | **默认关闭** | `APP_WIFI_ENABLE=0`，空凭据不连接；关闭时 `app_cloud.c` 为空壳 |
| USB 热像下载 | **未实测** | 4096B/包、双传输与 `mag_cali.bin` 下载路径/长度未对实物 |
| 音频 / TTS | **未实测** | ES8311 24kHz/30dB、SYN6288 约 70 字字表、9600 波特率未实测 |
| 引脚注意 | — | GPIO46 是 strapping 脚；备用麦克风宏 GPIO35/36/37 与 OV2640 D6/D7、USART2 RX 撞脚（当前 `AUDIO_USE_EXTERNAL_I2S_MIC=0`） |

### 计划中

- 温度标定（黑体/原厂 NUC 表）与热点阈值标定；OV2640/OV5640 选型、抓图与可见光上传；完整中文字库与 LCD 上屏验证；整机烧录联调、运动版硬件验证、WiFi 上传配置验证。

## 4. 软件架构与目录映射（0 移动）

| 分类 | 现有路径 |
|---|---|
| firmware | `main/ESP32-S31/`（ESP-IDF）、`main/STM32F103CBT6/`（SPL V3.5.0 + Makefile）、`firmware/STM32F103CBT6/`（STM32 产物） |
| docs | `README.md`、`README_交付说明.md`、`CONTRIBUTING.md`、`交接说明_给下一个AI.md`、`报告/*.md`、`THIRD_PARTY_NOTICES.md`、`docs/` |
| hardware / 接线 | `main/ESP32-S31/main/bsp_pinmap.h`、`main/STM32F103CBT6/inc/board_config.h`、三份 HTML 图表（独立整理，冲突以源码为准） |
| build_logs | `build_logs/s31_build_07.log`、`stm32_build_04_default.log`、`stm32_build_04_motion.log` |
| archive（历史快照） | `提示词_01/02_*.md`、`源码_01/02_*.md`（首次源码快照，最新以 `main/` 为准） |
| tests / 自测 | `app_console.c` esp_console 自测命令、`报告/方案对照_功能实现核查.md` |

数据流：MAG160 USB → `app_thermal.c` → 标定 `app_calib.c` → 热点 `app_hotspot.c` → 判定 → `app_link.c` JSON/UART → STM32 `comm.c`/`ui.c` 显示与运动；可选 SD 归档、TTS 播报、HTTP 上传（默认关闭）。

## 5. 环境、构建、烧录

```bash
# ESP32-S31（工程需放在纯 ASCII 路径）
cd main/ESP32-S31
idf.py --preview set-target esp32s31    # 仅首次；仓库不含 sdkconfig
idf.py build
idf.py -p COMx flash monitor

# STM32F103CBT6（需 arm-none-eabi-gcc 与 SPL V3.5.0）
cd main/STM32F103CBT6
make SPL_DIR=/path/to/STM32F10x_StdPeriph_Lib_V3.5.0
```

- ESP-IDF v6.1.0；`--preview` 只在 `set-target` 强制；首次构建需联网拉取 `espressif/usb 1.6.0` 与 `espressif/esp_codec_dev 1.6.2` 到 `managed_components/`；慢可设 `IDF_PY_BUILD_JOBS=3`。
- `main/ESP32-S31/` 为归档源码副本，原构建工程在构建机桌面；克隆后需按上面命令重新生成 `sdkconfig` 与 `managed_components` 再编译（本次未重跑，原始日志见 `build_logs/`）。
- 默认 STM32 固件：`firmware/STM32F103CBT6/thermal_robot_stm32.bin`（38,324 B）；烧录用 ST-Link（SWD）或串口 ISP。

## 6. 配置项

- S31：`main/ESP32-S31/main/app_config.h`、`bsp_pinmap.h`；WiFi/上传默认关闭，无硬编码凭据。
- STM32：`main/STM32F103CBT6/inc/board_config.h`、`config.h`；`ENABLE_MOTION_DRIVE` 默认 0。
- 烧录参数（README）：`dio / 80MHz / 16MB`，偏移 `0x2000` bootloader、`0x8000` 分区表、`0x10000` app。

## 7. 已知问题与文档注意事项

1. README 写 `main/ESP32-S31` “共 30 个文件（根 4 + main 27）”；当前树约 31 个，且目录说明漏列 `app_hotspot.c/h`。
2. `交接说明_给下一个AI.md` 存在多处口径矛盾（归档副本角色、行号过期、字模 70 vs 76、未验证项 9 vs 10 条、“STM32 未经编译验证”与 0 error 0 warning 冲突）；本文以构建日志与当前 README 为准，交接说明按历史参考使用。
3. 三份根目录 HTML 的引脚数据为独立整理，冲突时以 `bsp_pinmap.h` 为准。
4. README/交接说明/`build_logs/` 原含本机绝对路径与构建机会话 ID；本次已替换为占位符。
5. 音频 codec 与板型存在疑点：本仓库写 Function-CoreBoard-1 + ES8311，同账号其他仓库实测板型为 CB V1.1 + ES8389，需确认目标实物板。
6. `源码_01/02_*.md` 是首次源码快照，可能与 `main/` 已漂移，不要当最新源码修改。
7. `managed_components/` 未声明忽略；首次构建后会成为未跟踪目录，是否提交自行决定。
8. 许可证 MIT；第三方归属见 `THIRD_PARTY_NOTICES.md`（SPL 源码不在仓库内）。

## 8. 本次验证

- 仅改 Markdown 与构建日志中的路径文本，未改源码/链接脚本/Makefile/固件。
- 已检查 README 相对链接（LICENSE、CONTRIBUTING、THIRD_PARTY_NOTICES、README_交付说明）与占位符替换。
- 未重新编译、未烧录；硬件验收未执行。

## 9. 移动对照表与回滚

- 移动对照表：无（全部文件保持原路径）。
- 回滚：`git revert <提交号>`；不改写历史、不删除标签/分支。
