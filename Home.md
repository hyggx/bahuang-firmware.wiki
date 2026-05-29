# 八方固件 · Wiki 首页

> 专为泉盛 UV-K6 V3 / UV-K1 / UV-K1(8) 打造的中文自定义固件

---

## 目录

| 页面 | 说明 |
|------|------|
| [[菜单参考]] | 所有菜单项的取值范围与说明 |
| [[快捷键参考]] | 全部 F+N 组合键与长按操作 |
| [[中文字体刷写]] | CJK 字体安装步骤（网页工具） |
| [[CJK-Font-Flash-Python\|Python 脚本刷字体]] | 使用 Python 脚本手动刷写字体 |
| [[常见问题]] | 刷机、写频、兼容性等常见疑问 |

---

## 支持机型

| 机型 | 主控芯片 | 是否支持 |
|------|---------|---------|
| 泉盛 UV-K5 V3 | PY32F071 | ✅ |
| 泉盛 UV-K6 V3 | PY32F071 | ✅ |
| 泉盛 UV-K1 | PY32F071 | ✅ |
| 泉盛 UV-K1(8) | PY32F071 | ✅ |
| 泉盛 UV-K5 V1 | DP32G030 | ❌ 不支持，刷入会变砖 |
| 泉盛 UV-K6 V1 | DP32G030 | ❌ 不支持，刷入会变砖 |

---

## 主要功能

| 类别 | 功能 |
|------|------|
| **接收 / 发射** | 宽频接收、四档功率、CTCSS/DCS、AM Fix、区域发射锁定 |
| **信道管理** | 999 信道、拼音中文名称编辑、24 扫描列表、极速扫描 |
| **频谱分析仪** | F+5 一键开启，信道名叠加 |
| **FM 收音机** | 76–108 MHz，20 个电台存储，自动搜台 |
| **中文输入法** | 拼音联想候选字（需配合 CJK 字体） |
| **省电 / 系统** | 1 min–2 h 自动休眠，背光亮度 / 渐变淡出 |

---

## 快速开始

### 1. 备份校准数据

> **强烈建议在刷机前先备份**，丢失校准数据将影响发射频率准确度。

1. 对讲机正常开机后用 USB 连接电脑
2. 用 **Chrome / Edge** 打开 [uvtools2](https://armel.github.io/uvtools2/?mode=dump)，切换到 **Dump** 标签
3. 点击 `Dump Calibration Data` → 选串口 → 下载 `calibration.dat` 保存好

### 2. 进入 DFU 刷机模式

1. 按住 **PTT 键** 不放
2. 拨动电源开关开机（顶部 LED 亮起 = DFU 就绪）
3. 插入 USB 线

### 3. 刷入固件

打开 [uvtools2](https://armel.github.io/uvtools2/?mode=flash)，选择从 [Releases](https://github.com/hyggx/bafang-firmware/releases) 下载的 `.bin` 文件，点击 `Flash Firmware`。

### 4. 刷写中文字体

固件刷完后正常开机，打开 **[https://hyggx.github.io/bafang-firmware/](https://hyggx.github.io/bafang-firmware/)**，用 Chrome / Edge 完成字体写入。详见 [[中文字体刷写]]。

---

## 版本说明

| 版本 | 说明 |
|------|------|
| **Default** | 日常推荐：频谱、FM、VOX、音频调节、扫描加速等完整功能集 |
| **Full** | 全功能（含游戏、截图、AirCopy、救援操作等） |
| **Custom** | 开发者用，继承 Default，可自行增删功能开关 |

---

## 重要提示

> 🔴 **本固件仅适用于 PY32F071 主控机型。切勿刷入旧款 UV-K5/K6 V1（DP32G030），否则变砖。**

使用本固件的风险完全由您自行承担，不提供任何形式的保证。

## 📡 VFO — 当前信道参数

| 显示名 | 说明 | 取值 |
|--------|------|------|
| Step | 频率步进 | 0.01 / 0.05 / 0.1 / 0.25 / 0.5 / 1 / 2.5 / 5 / 6.25 / 8.33 / 10 / 12.5 / 20 / 25 / 50 / 100 kHz |
| Power | 发射功率 | VLow（≈0.5W） / Low（≈1W） / Mid（≈2W） / High（≈5W） |
| W/N | 信道带宽 | Wide（25kHz） / Narrow（12.5kHz） |
| Mode | 调制模式 | FM / AM / USB |
| RxDCS | 接收数字静噪 | OFF / D023N … |
| RxCTCS | 接收亚音 | OFF / 67.0 Hz … |
| TxDCS | 发射数字静噪 | OFF / D023N … |
| TxCTCS | 发射亚音 | OFF / 67.0 Hz … |
| TxODir | 发射频率偏移方向 | OFF / + / - |
| TxOffs | 发射偏移量 | 0.00000 – 99.99750 MHz |
| BusyCL | 忙频锁定 | OFF / ON（信道占用时禁止发射） |
| Compnd | 压扩（Compander） | OFF / TX / RX / TX+RX |
| Scramb | 音频加扰 | OFF / 1–10 |

## 📋 信道管理

| 显示名 | 说明 |
|--------|------|
| ChList | 浏览所有已存信道 |
| ChSave | 将当前 VFO 频率保存到信道 |
| ChName | 编辑信道名称（最多 10 显示格，支持拼音输入中文） |
| ChDele | 删除指定信道 |
| 1 Call | 设置一键呼叫信道号 |
| ScList | 设置当前信道所属扫描列表（1–24 / ALL） |
| ScPri | 扫描时优先检测的信道列表 |
| PriCh1 | 优先扫描信道 1 |
| PriCh2 | 优先扫描信道 2 |
| ScnRev | 扫描恢复方式：超时 / 按键 / 无静噪 |

## 📻 收发设置

| 显示名 | 说明 | 取值 |
|--------|------|------|
| Sql | 静噪等级 | 0（开放）– 9 |
| RxMode | 双 VFO 接收模式 | Main Only / Dual Watch / Cross Watch |
| VOX | 声控发射 | OFF / 1–10 |
| TxTOut | 发射超时自动断 | OFF / 30s / 1–10 min |
| Mic | 麦克风增益 | 0–4 |
| Roger | 结束提示音 | OFF / Roger / MDC |
| STE | 静噪拖尾消除 | OFF / ON |
| RP STE | 中继静噪拖尾消除 | OFF / 1–10 |
| AM Fix | AM 自动增益修正 | OFF / ON |

## 🔢 DTMF

| 显示名 | 说明 |
|--------|------|
| UPCode | PTT 按下发送的 DTMF 码 |
| DWCode | PTT 释放发送的 DTMF 码 |
| PTT ID | PTT ID 发送时机：OFF / 按下 / 释放 / 两者 |
| D ST | DTMF 侧音（监听自己发的码） |
| D Prel | PTT ID 前置延迟（ms） |
| D Live | 实时 DTMF 解码显示 |

## 🖥️ 界面 / 按键

| 显示名 | 说明 | 取值 |
|--------|------|------|
| ChDisp | 信道显示格式 | 频率 / 信道号 / 信道名 / 名+频率 |
| POnMsg | 开机欢迎消息 | OFF / Message / Voltage |
| BatTxt | 电量显示形式 | None / Voltage / Percent |
| BLTime | 背光自动熄灭时间 | OFF / 5s / 10s … 3min |
| BLMin | 背光最低亮度（息屏后） | 0–9 |
| BLMax | 背光最高亮度 | 1–9 |
| BLTxRx | TX/RX 时自动开背光 | OFF / TX / RX / TX+RX |
| F1Shrt | F1 短按功能 | 见快捷键页 |
| F1Long | F1 长按功能 | 见快捷键页 |
| F2Shrt | F2 短按功能 | 见快捷键页 |
| F2Long | F2 长按功能 | 见快捷键页 |
| M Long | MENU 长按功能 | 见快捷键页 |
| KeyLck | 自动键盘锁定 | OFF / 自动锁定 |
| Beep | 按键提示音 | OFF / ON |

## ⚙️ 系统设置

| 显示名 | 说明 | 取值 |
|--------|------|------|
| BatSav | 省电模式 | OFF / 1:1 / 1:2 / 1:4 |
| Lang | 界面语言 | EN / 中文 |
| SysInf | 系统信息（固件版本、电压、频率校准值等） | 只读 |

## 🔒 隐藏菜单

> 进入方法：关机后同时按住 **PTT + 上侧键** 开机。

| 显示名 | 说明 |
|--------|------|
| F Lock | 发射频段锁定（FCC / CE / GB / CA / PMR 等） |
| 350 En | 解锁 350 MHz 段发射 |
| BatCal | 电池电压校准 |
| BatTyp | 电池容量类型（1600 / 2200 mAh） |
| Reset | 恢复出厂设置（**不可撤销**） |