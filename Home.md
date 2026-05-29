# 菜单参考

> 菜单分 6 个分类，按 MENU 键进入分类，再按 MENU 进入子项调整值，EXIT 退出。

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