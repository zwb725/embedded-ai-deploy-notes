# 02 BSP 编译与烧录

## 1. 目标

本阶段目标是将 RT-AK 自动生成的模型文件编进 K210 RT-Thread BSP，并烧录到 K210 开发板。

输入：

```text
applications/mnist_kmodel.c
applications/rt_ai_mnist_model.c
applications/rt_ai_mnist_model.h

输出：

rtthread.bin
## 2. 编译 BSP

进入 BSP 目录：

cd C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210

设置工具链环境：

$GCC = "C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\xpack-riscv-none-embed-gcc-8.3.0-1.2\bin"

$env:Path = "C:\RT-AK\.venv-rtak-k210\Scripts;$GCC;$env:Path"
$env:RTT_EXEC_PATH = $GCC

执行编译：

scons -j 6

编译成功后生成：

rtthread.elf
rtthread.bin
rtthread.map

实际输出示例：

LINK rtthread.elf
riscv-none-embed-objcopy -O binary rtthread.elf rtthread.bin
riscv-none-embed-size rtthread.elf

text    data     bss     dec     hex filename
338152  3072   29313  370537   5a769 rtthread.elf

scons: done building targets.
## 3. 烧录文件选择

K-Flash 中选择的固件是：

C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin

不是：

mnist.kmodel

原因：

mnist.kmodel 已经被转换为 mnist_kmodel.c，并参与 BSP 编译。
最终真正烧录到 K210 的是包含模型数据和 RT-Thread 系统的 rtthread.bin。
## 4. K-Flash 参数
Device: COM4
Baud rate: 115200 / 921600
Chip: In-Chip
Firmware: C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin

设备管理器中确认串口：

USB-SERIAL CH340 (COM4)
## 5. ISP 问题

烧录过程中曾出现：

Unable to enter ISP

该问题说明 PC 已经识别 COM 口，但芯片没有进入下载模式。

处理方式：

1. 确认选择正确串口 COM4
2. 降低波特率到 115200
3. 确认没有串口助手占用 COM4
4. 按住 BOOT
5. 按 RESET
6. 松开 RESET
7. 等待烧录开始
8. 松开 BOOT
## 6. 烧录后现象

烧录后 LCD 不再显示原来的 pred: 9 / 2 / 3，说明旧固件已经被覆盖。

但 LCD 黑屏不代表程序异常。当前 RT-Thread BSP 未必初始化 LCD，因此应以串口输出作为主要判断依据。

## 7. 阶段结论

本阶段完成：

RT-AK 模型文件
    ↓
scons 编译
    ↓
rtthread.bin
    ↓
K-Flash 烧录
    ↓
板端启动

下一步需要解决串口 console 输出问题。