# 02 BSP 编译与烧录

## 1. 实验目标

本阶段目标是将 RT-AK 自动生成的模型文件编译进 K210 RT-Thread BSP，并将生成的固件烧录到 K210 开发板。

上一阶段已经生成并拷贝到 BSP 的文件包括：

```text
applications/mnist_kmodel.c
applications/rt_ai_mnist_model.c
applications/rt_ai_mnist_model.h
```

本阶段的核心链路为：

```text
RT-AK 自动生成的模型文件
    ↓
K210 RT-Thread BSP
    ↓
scons 编译
    ↓
rtthread.elf / rtthread.bin / rtthread.map
    ↓
K-Flash 烧录
    ↓
K210 板端启动
```

本阶段最终需要烧录的文件是：

```text
rtthread.bin
```

---

## 2. 编译 BSP

进入 K210 BSP 目录：

```powershell
cd C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210
```

设置 RISC-V 交叉编译工具链路径：

```powershell
$GCC = "C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\xpack-riscv-none-embed-gcc-8.3.0-1.2\bin"
```

将 Python 虚拟环境和 RISC-V GCC 加入当前 PowerShell 环境变量：

```powershell
$env:Path = "C:\RT-AK\.venv-rtak-k210\Scripts;$GCC;$env:Path"
$env:RTT_EXEC_PATH = $GCC
```

执行编译：

```powershell
scons -j 6
```

其中：

```text
scons       RT-Thread BSP 使用的构建工具
-j 6        使用 6 个并行任务加速编译
```

---

## 3. 编译成功结果

编译成功后，BSP 目录下会生成：

```text
rtthread.elf
rtthread.bin
rtthread.map
```

文件含义：

```text
rtthread.elf    带符号信息的可执行文件，主要用于调试和分析
rtthread.bin    最终烧录到 K210 Flash 中运行的二进制固件
rtthread.map    链接映射文件，用于查看符号地址、段大小和内存分布
```

实际编译输出示例：

```text
LINK rtthread.elf
riscv-none-embed-objcopy -O binary rtthread.elf rtthread.bin
riscv-none-embed-size rtthread.elf

text    data     bss     dec     hex filename
338152  3072   29313  370537   5a769 rtthread.elf

scons: done building targets.
```

看到：

```text
scons: done building targets.
```

说明 BSP 编译完成。

---

## 4. 烧录文件选择

K-Flash 中需要选择的固件文件是：

```text
C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin
```

不是：

```text
mnist.kmodel
```

原因是：

```text
mnist.kmodel
    ↓
转换成 mnist_kmodel.c
    ↓
作为 C 数组参与 BSP 编译
    ↓
链接进 rtthread.elf
    ↓
通过 objcopy 生成 rtthread.bin
```

所以最终真正烧录到 K210 板端的是：

```text
rtthread.bin
```

它包含：

```text
RT-Thread 系统
K210 BSP 代码
RT-AK 模型注册代码
mnist.kmodel 转换后的模型数组数据
```

---

## 5. K-Flash 烧录参数

K-Flash 中的参数设置如下：

```text
Device:     COM4
Baud rate:  115200 或 921600
Chip:       In-Chip
Firmware:   C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin
```

其中，串口号需要在 Windows 设备管理器中确认。

本次实际识别到的串口为：

```text
USB-SERIAL CH340 (COM4)
```

因此 K-Flash 中选择：

```text
COM4
```

---

## 6. ISP 下载模式问题

烧录过程中曾出现：

```text
Unable to enter ISP
```

该错误说明：

```text
PC 已经识别到串口
但 K210 芯片没有成功进入 ISP 下载模式
```

也就是说，问题通常不在 `rtthread.bin` 本身，而在下载模式进入流程、串口占用、波特率或 BOOT / RESET 操作上。

处理步骤：

```text
1. 确认 K-Flash 选择的是正确串口 COM4
2. 关闭串口助手、MobaXterm、XShell 等可能占用 COM4 的软件
3. 将烧录波特率先降低到 115200
4. 按住 BOOT 按键
5. 按一下 RESET 按键
6. 松开 RESET
7. 等待 K-Flash 开始下载
8. 下载开始后再松开 BOOT
```

如果 921600 波特率下载不稳定，可以优先使用：

```text
115200
```

虽然速度慢一些，但更稳定。

---

## 7. 烧录后的现象分析

烧录完成后，LCD 不再显示原来的：

```text
pred: 9 / 2 / 3
```

这说明原来的旧固件已经被新的 `rtthread.bin` 覆盖。

但需要注意：

```text
LCD 黑屏不一定代表程序异常
```

原因是当前烧录进去的 BSP 主要完成的是：

```text
RT-Thread 启动
RT-AK 模型文件集成
MNIST 模型注册
```

并不一定包含完整的 LCD 初始化、图像显示和 MNIST 推理显示逻辑。

因此，本阶段判断是否成功，不应该优先看 LCD，而应该优先看串口 console 输出。

重点观察是否出现类似日志：

```text
[AI.I]register model mnist
```

如果能看到该日志，说明：

```text
rt_ai_mnist_model.c 中的模型注册代码已经执行
mnist 模型已经被加入 RT-AK 模型管理框架
```

但这仍然只代表模型注册成功，不代表已经完成一次 MNIST 推理。

完整推理还需要应用代码调用：

```text
rt_ai_find()
rt_ai_init()
rt_ai_run()
rt_ai_output()
```

---

## 8. 当前阶段完成情况

本阶段已经完成：

```text
RT-AK 自动生成模型文件
    ↓
放入 BSP applications 目录
    ↓
scons -j 6 编译
    ↓
生成 rtthread.elf / rtthread.bin / rtthread.map
    ↓
K-Flash 选择 rtthread.bin
    ↓
烧录到 K210 开发板
```

其中，最关键的判断点是：

```text
烧录文件选择 rtthread.bin，而不是 mnist.kmodel
```

因为 `mnist.kmodel` 已经被转换成 C 数组，并作为固件的一部分参与链接。

---

## 9. 本阶段结论

本阶段完成的是：

```text
模型文件编译进 BSP
并将包含模型数据的 rtthread.bin 烧录到 K210 板端
```

准确表述为：

```text
将 RT-AK 自动生成的 mnist_kmodel.c、rt_ai_mnist_model.c 和 rt_ai_mnist_model.h
加入 K210 RT-Thread BSP 后，使用 scons 完成编译，生成 rtthread.bin。
随后通过 K-Flash 将 rtthread.bin 烧录到 K210 开发板。
本阶段验证重点不是 LCD 显示，而是串口 console 中是否能看到 RT-Thread 启动日志和 mnist 模型注册日志。
```

下一步需要解决：

```text
K210 串口 console 输出问题
```

目标是在串口终端中看到：

```text
RT-Thread 启动日志
msh 命令行
[AI.I]register model mnist
```
