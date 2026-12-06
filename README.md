# jiewaishengzhi
「节外生智」是一台桌面陪伴机器人，面向歌迷粉丝，缺少陪伴的群体。传统音乐周边是静态收藏，没有互动体验，当代年轻人社交边界感强，机器人可以既有IP定制收藏价值，又有聊天陪伴功能。节外生智是一台能听懂音乐，记住你情绪的可交互类脑智能终端。


> 能听懂音乐，记住你情绪的可交互类脑智能终端

节外生智是一台基于 ESP32-S3 和小智 AI 的桌面机器人。它用麦克风和扬声器与你对话，用 OLED 屏幕显示文字和眼睛表情，也能用双轴舵机点头、摇头、转头，或跟随预设的音乐节拍做动作。

## 已实现功能

| 功能 | 体验 |
| --- | --- |
| 语音对话 | 连接 Wi-Fi 后，可短按 BOOT 开始对话。默认可说「你好小智」触发本地唤醒。对话服务负责语音识别、模型回复和语音合成，OLED 显示识别文本及回复。 |
| 情绪响应 | 根据小智服务返回的情绪标签和 AI 回复中的关键词，显示开心、悲伤、惊讶、困惑等表情，并联动点头、摇头等动作。 |
| 表情模式 | 长按 BOOT 在对话界面与眼睛界面之间切换。空闲时可看到单次眨眼、连续眨眼或左右张望。 |
| 音乐节奏演示 | 双击 BOOT 启动约 62 秒的舵机编排。机器人随配套音频依次摆头、轻轻点头、左右张望，并在底鼓重拍处压低头部。 |
| 音量与设备控制 | 支持按键调节音量，也可在对话中说「音量调到 50」或「静音」。设备端 MCP 提供状态查询与音量设置，音量范围为 0–100。 |
| 联网与升级 | 支持 Wi-Fi 热点配网，可在编译时启用声波配网。固件通过 WebSocket 或 MQTT + UDP 连接兼容的小智服务，并按服务端下发的信息检查与执行 OTA 固件升级。 |
| 音频自检 | 在配网模式下可录音并通过扬声器回放，用于检查麦克风和扬声器。 |
| 状态提示 | OLED 显示联网、聆听、播报和音量等状态，板载 LED 提示配网、聆听、播报和升级等阶段。 |

当前音乐演示使用配套音频的预设节拍时间轴。固件在运行期间维护当前情绪状态，跨会话保存和回顾用户情绪是项目愿景。

## 硬件与接线

目标板为 **ESP32-S3 N16R8**（16 MB Flash、8 MB PSRAM），搭配 128 × 64 的 SSD1306 OLED、INMP441 麦克风、MAX98357A 音频放大器、扬声器和两只 SG90 舵机。

| 模块 | ESP32-S3 接线 |
| --- | --- |
| SSD1306 OLED | SDA → GPIO41，SCL → GPIO42，I²C 地址 `0x3C`，VCC 接 3.3 V |
| INMP441 麦克风 | SD → GPIO6，WS → GPIO4，SCK → GPIO5，VDD 接 3.3 V，L/R 接地 |
| MAX98357A 音频放大器 | DIN → GPIO7，BCLK → GPIO15，LRC → GPIO16，VIN、SD 接 3.3 V，GAIN 接地 |
| 扬声器 | 接 MAX98357A 的扬声器输出端 |
| 水平和垂直舵机 | 水平信号 → GPIO11，垂直信号 → GPIO12，舵机接 5 V 电源，电源地与开发板共地 |
| 按键 | BOOT → GPIO0，音量 + → GPIO40，音量 − → GPIO39，按下接地 |

各模块的 GND 与开发板共地。具体设计可查阅 [赛博太白 DeskEmoji 开源 PCB](https://oshwhub.com/jorellee/xiao-zhi-ai-ji-qi-ren-deskemoji-da-ban)和[板卡引脚定义](main/boards/esp32-s3n16r8-emoji/board_config.h)。

## 编译和烧录

### 直接烧录

下载 [ESP32-S3 N16R8 完整烧录固件](firmware/esp32-s3n16r8-emoji-listen.bin)。合并镜像包含引导程序、分区表、OTA 初始化数据、语音唤醒模型和应用程序，支持语音对话、OLED 表情和《Listen》舵机动作。通过 USB 连接开发板，将 `COM3` 换成实际串口，在已安装 Python 的终端中执行以下命令。

```shell
python -m pip install esptool==4.14.0
python -m esptool --chip esp32s3 --port COM3 write_flash 0x0 firmware/esp32-s3n16r8-emoji-listen.bin
```

烧录完整镜像会清除原有配网信息。重启后按[首次使用](#首次使用)重新配网。

### 从源码编译

1. 从 Gitee 下载或克隆仓库，安装 ESP-IDF 5.4 或更新版本，在已加载 ESP-IDF 环境的终端进入仓库根目录。
2. 选择 ESP32-S3 芯片目标并打开配置菜单。

   ```shell
   idf.py set-target esp32s3
   idf.py menuconfig
   ```

3. 在 `Xiaozhi Assistant → Board Type` 中选择 `ESP32-S3N16R8-EMOJI 表情机器人开发板`，保存后退出。ESP32-S3 的默认配置适用于 16 MB Flash 和 8 MB PSRAM。
4. 接上开发板 USB 数据线，编译、烧录并查看串口日志。将 `COM3` 换成设备的实际串口，Linux 下例如 `/dev/ttyACM0`。

   ```shell
   idf.py build
   idf.py -p COM3 flash monitor
   ```

## 首次使用

1. 设备首次开机进入配网模式。用手机或电脑连接屏幕上显示的 `Xiaozhi-XXXX` 热点，在浏览器打开 `http://192.168.4.1`，选择可用的 2.4 GHz Wi-Fi 并输入密码。
2. 设备联网后，若提示激活，按屏幕或语音提示获取激活码，再将设备绑定到 [小智 AI 控制台](https://xiaozhi.me)。
3. 等待设备进入待命状态，按下表体验各项功能。

| 操作 | 效果 |
| --- | --- |
| 短按 BOOT | 待命时开始对话，聆听时结束会话，播报时打断回复 |
| 长按 BOOT | 切换对话界面与表情界面 |
| 双击 BOOT | 启动预设音乐演示 |
| 短按音量 + / − | 音量增加 / 减少 10 |
| 长按音量 + / − | 切至最大音量 / 静音 |

配网时可短按一次 BOOT 录音，再短按一次结束录音并回放。使用自建的兼容服务时，可在编译前通过 `Xiaozhi Assistant → Default OTA URL` 设置服务提供的地址。也可在同一菜单中启用 `Enable Acoustic WiFi Provisioning`，使用[声波配网页面](scripts/sonic_wifi_config.html)发送 Wi-Fi 配置信息。

### 音乐演示

从 [《Listen》机器人舞蹈演示](Listen-机器人舞蹈.mp4) 的 `0:00` 播放，视频内含配套音轨。将 BOOT 双击的**第二下按下**对准播放起点。也可直接双击 BOOT 查看整套舵机动作。

| 音频时间 | 机器人动作 |
| --- | --- |
| 0:00–0:12 | 从当前姿势平滑回正，随后轻轻左右摆头 |
| 0:12–0:23 | 面向正前方轻轻点头 |
| 0:23–0:34 | 边点头边随机左右张望 |
| 0:34–1:01.577 | 随底鼓重拍低头，在鼓点之间抬头，配合左右摆动，结束时回正 |

可用 **0:34.390** 的首个预设底鼓重拍检查播放与动作是否对齐。

## 代码入口

| 路径 | 内容 |
| --- | --- |
| [`main/boards/esp32-s3n16r8-emoji/`](main/boards/esp32-s3n16r8-emoji/) | 本项目板卡适配、按键、OLED 表情、情绪响应与双轴舵机编排 |
| [`main/application.cc`](main/application.cc) | 设备状态、对话流程与服务端消息处理 |
| [`main/audio/`](main/audio/) | 音频采集与播放、本地唤醒、音频处理和 Opus 编解码 |
| [`main/protocols/`](main/protocols/) | WebSocket、MQTT + UDP 通信实现 |
| [`main/mcp_server.cc`](main/mcp_server.cc) | 设备端 MCP 工具 |

开发文档包括 [MCP 使用说明](docs/mcp-usage.md) · [MCP 协议交互](docs/mcp-protocol.md) · [WebSocket 协议](docs/websocket.md) · [MQTT + UDP 协议](docs/mqtt-udp.md)

## 开源许可与致谢

项目代码采用 [MIT 许可证](LICENSE)。语音交互基于 [小智 AI 固件项目](https://github.com/78/xiaozhi-esp32)，板卡设计来自 [赛博太白 DeskEmoji 硬件项目](https://oshwhub.com/jorellee/xiao-zhi-ai-ji-qi-ren-deskemoji-da-ban)。
