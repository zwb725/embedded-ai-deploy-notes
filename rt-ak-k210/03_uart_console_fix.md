# 03 UART Console 适配问题

## 1. 问题现象

烧录 `rtthread.bin` 后：

```text
1. LCD 不再显示原来的 pred 示例程序
2. 设备管理器能看到 USB-SERIAL CH340 (COM4)
3. 串口助手打开 COM4，115200，8N1
4. 按 RESET 后没有任何输出
5. 开发板已经切到 UART1 模式

初步判断：

烧录大概率成功，但 RT-Thread console 输出没有走到 CH340 对应的 UART1。

## 2. 排查 rtconfig.h

执行：

cd C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210

Select-String -Path .\rtconfig.h -Pattern "RT_CONSOLE_DEVICE_NAME|RT_USING_CONSOLE|RT_USING_SERIAL|UART"

输出关键内容：

#define RT_USING_CONSOLE
#define RT_CONSOLE_DEVICE_NAME "uarths"

#define RT_USING_SERIAL

#define BSP_USING_UART_HS

#define BSP_USING_UART1
#define BSP_UART1_TXD_PIN 32
#define BSP_UART1_RXD_PIN 31
## 3. 根因分析

当前 BSP 的 console 配置为：

#define RT_CONSOLE_DEVICE_NAME "uarths"

但开发板通过 CH340 暴露到 PC 的是 UART1，即：

USB-SERIAL CH340 (COM4)

因此：

rt_kprintf()
    ↓
RT-Thread console
    ↓
uarths
    ↓
没有输出到 CH340 COM4

而串口助手打开的是 COM4，所以看不到任何信息。

## 4. 修改方案

将 rtconfig.h 中：

#define RT_CONSOLE_DEVICE_NAME "uarths"

修改为：

#define RT_CONSOLE_DEVICE_NAME "uart1"

保持 UART1 引脚配置：

#define BSP_USING_UART1
#define BSP_UART1_TXD_PIN 32
#define BSP_UART1_RXD_PIN 31
## 5. 重新编译与烧录

重新编译：

cd C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210
scons -j 6

重新烧录：

C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin

串口助手参数：

COM: COM4
Baudrate: 115200
Data bits: 8
Stop bits: 1
Parity: None
Flow control: None
## 6. 验证结果

最终串口输出：

heap: [0x800746e1 - 0x80600000]

 \ | /
- RT -     Thread Operating System
 / | \     4.0.3 build Jun  9 2026
 2006 - 2020 Copyright by rt-thread team
[AI.I]register model mnist
msh >Hello RT-Thread!

这说明：

1. K210 RT-Thread BSP 启动成功
2. UART1 console 配置正确
3. rt_kprintf 输出正常
4. RT-AK 模型注册成功
5. mnist 模型已经被注册到 RT-AK 框架中
## 7. 工程经验总结

这个问题的本质不是模型问题，也不是烧录问题，而是：

BSP console 设备名
    ≠
开发板实际连接到 USB-CH340 的 UART

排查思路：

串口无输出
    ↓
确认 COM 口存在
    ↓
确认板子使用 UART1 模式
    ↓
检查 RT_CONSOLE_DEVICE_NAME
    ↓
发现 console = uarths
    ↓
修改为 uart1
    ↓
重新编译烧录
    ↓
串口输出正常