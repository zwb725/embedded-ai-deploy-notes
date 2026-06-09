# 03 UART Console 适配问题

## 1. 问题现象

烧录新的 `rtthread.bin` 后，板端现象如下：

```text
1. LCD 不再显示原来的 pred 示例程序
2. Windows 设备管理器中能看到 USB-SERIAL CH340 (COM4)
3. 串口助手打开 COM4，参数为 115200，8N1
4. 按 RESET 后串口助手没有任何输出
5. 开发板已经切到 UART1 模式
```

初步判断：

```text
rtthread.bin 大概率已经烧录成功
但 RT-Thread console 输出没有走到 CH340 对应的 UART1
```

因此，这个问题的重点不在模型转换，也不在 BSP 编译，而在 **RT-Thread console 设备名和开发板实际串口硬件连接不一致**。

---

## 2. 排查 rtconfig.h

进入 BSP 目录：

```powershell
cd C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210
```

搜索 console 和 UART 相关配置：

```powershell
Select-String -Path .\rtconfig.h -Pattern "RT_CONSOLE_DEVICE_NAME|RT_USING_CONSOLE|RT_USING_SERIAL|UART"
```

输出关键内容如下：

```c
#define RT_USING_CONSOLE
#define RT_CONSOLE_DEVICE_NAME "uarths"

#define RT_USING_SERIAL

#define BSP_USING_UART_HS

#define BSP_USING_UART1
#define BSP_UART1_TXD_PIN 32
#define BSP_UART1_RXD_PIN 31
```

这里可以看到两个关键信息：

```text
1. RT-Thread console 当前绑定的是 uarths
2. BSP 中已经启用了 UART1，并且 UART1 引脚为 TXD=32、RXD=31
```

---

## 3. 根因分析

当前 BSP 的 console 配置为：

```c
#define RT_CONSOLE_DEVICE_NAME "uarths"
```

但开发板通过 CH340 暴露到 PC 的串口是 UART1：

```text
USB-SERIAL CH340 (COM4)
```

也就是说，当前实际链路是：

```text
rt_kprintf()
    ↓
RT-Thread console
    ↓
uarths
    ↓
没有输出到 CH340 对应的 COM4
```

而串口助手打开的是：

```text
COM4
```

因此，串口助手看不到任何输出。

这个问题的本质是：

```text
RT-Thread console 设备名
    ≠
开发板 USB-CH340 实际连接的 UART 设备
```

---

## 4. 修改方案

将 `rtconfig.h` 中的 console 设备名从 `uarths` 修改为 `uart1`。

修改前：

```c
#define RT_CONSOLE_DEVICE_NAME "uarths"
```

修改后：

```c
#define RT_CONSOLE_DEVICE_NAME "uart1"
```

保持 UART1 相关配置不变：

```c
#define BSP_USING_UART1
#define BSP_UART1_TXD_PIN 32
#define BSP_UART1_RXD_PIN 31
```

修改后的含义是：

```text
rt_kprintf()
    ↓
RT-Thread console
    ↓
uart1
    ↓
CH340
    ↓
PC 串口助手 COM4
```

这样串口助手才能看到 RT-Thread 的启动日志和 `rt_kprintf()` 输出。

---

## 5. 重新编译 BSP

修改 `rtconfig.h` 后，必须重新编译 BSP。

进入 BSP 目录：

```powershell
cd C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210
```

确认工具链环境变量：

```powershell
$GCC = "C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\xpack-riscv-none-embed-gcc-8.3.0-1.2\bin"

$env:Path = "C:\RT-AK\.venv-rtak-k210\Scripts;$GCC;$env:Path"
$env:RTT_EXEC_PATH = $GCC
```

重新编译：

```powershell
scons -j 6
```

编译成功后重新生成：

```text
rtthread.elf
rtthread.bin
rtthread.map
```

本次仍然需要烧录：

```text
C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin
```

---

## 6. 重新烧录

K-Flash 中选择：

```text
Device:     COM4
Baud rate:  115200 或 921600
Chip:       In-Chip
Firmware:   C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin
```

建议优先使用较低波特率验证：

```text
115200
```

确认烧录文件仍然是：

```text
rtthread.bin
```

不是：

```text
mnist.kmodel
```

原因是 `mnist.kmodel` 已经被转换为 `mnist_kmodel.c`，并在 BSP 编译阶段链接进 `rtthread.bin`。

---

## 7. 串口助手参数

串口助手参数设置如下：

```text
COM:          COM4
Baudrate:     115200
Data bits:    8
Stop bits:    1
Parity:       None
Flow control: None
```

即常说的：

```text
115200, 8N1
```

烧录完成后，重新打开串口助手，然后按开发板 `RESET`。

---

## 8. 验证结果

最终串口输出如下：

```text
heap: [0x800746e1 - 0x80600000]

 \ | /
- RT -     Thread Operating System
 / | \     4.0.3 build Jun  9 2026
 2006 - 2020 Copyright by rt-thread team
[AI.I]register model mnist
msh >Hello RT-Thread!
```

该输出说明：

```text
1. K210 RT-Thread BSP 启动成功
2. UART1 console 配置正确
3. rt_kprintf 输出已经能通过 CH340 输出到 PC
4. msh shell 已经正常启动
5. RT-AK 模型注册代码已经执行
6. mnist 模型已经注册进 RT-AK 模型管理框架
```

其中最关键的日志是：

```text
[AI.I]register model mnist
```

它说明：

```text
rt_ai_mnist_model.c 中的模型注册逻辑已经执行
mnist 模型已经被 RT-AK 框架识别
```

但需要注意：

```text
register model mnist 只代表模型注册成功
不代表已经执行了一次 MNIST 推理
```

完整推理还需要应用层代码调用模型接口，例如：

```c
rt_ai_find();
rt_ai_init();
rt_ai_run();
rt_ai_output();
```

---

## 9. 工程经验总结

这个问题的本质不是：

```text
模型转换失败
BSP 编译失败
rtthread.bin 烧录失败
K210 芯片没有启动
```

而是：

```text
BSP console 设备名
    ≠
开发板实际连接到 USB-CH340 的 UART 设备
```

排查链路如下：

```text
串口无输出
    ↓
确认设备管理器中 COM 口存在
    ↓
确认串口助手参数为 115200, 8N1
    ↓
确认没有其他软件占用 COM4
    ↓
确认开发板已切到 UART1 模式
    ↓
检查 rtconfig.h 中的 RT_CONSOLE_DEVICE_NAME
    ↓
发现 console = uarths
    ↓
确认 BSP 已启用 UART1
    ↓
修改 console = uart1
    ↓
重新编译 BSP
    ↓
重新烧录 rtthread.bin
    ↓
串口输出正常
```

---

## 10. 本阶段结论

本阶段解决了 K210 RT-Thread BSP 串口 console 无输出问题。

准确表述为：

```text
烧录 RT-AK 集成后的 rtthread.bin 后，板端无串口输出。
排查 rtconfig.h 发现 RT-Thread console 默认绑定到 uarths，
而当前开发板 USB-CH340 实际连接的是 UART1。
将 RT_CONSOLE_DEVICE_NAME 从 "uarths" 修改为 "uart1" 后，
重新编译并烧录 rtthread.bin，串口成功输出 RT-Thread 启动日志、
msh shell 和 [AI.I]register model mnist 日志。
```

本阶段验证结果说明：

```text
RT-Thread BSP 启动成功
UART1 console 适配成功
RT-AK 模型注册成功
```

下一步可以进入：

```text
04 MNIST 推理应用代码适配
```

目标是编写或移植应用层代码，完成：

```text
rt_ai_find()
    ↓
rt_ai_init()
    ↓
rt_ai_run()
    ↓
rt_ai_output()
    ↓
打印 MNIST 推理结果
```
