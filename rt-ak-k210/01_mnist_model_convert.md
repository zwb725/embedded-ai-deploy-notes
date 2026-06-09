# 01 MNIST 模型转换流程

## 1. 实验目标

本阶段目标是使用 RT-AK K210 插件，将 `mnist.tflite` 转换为 K210 可运行的 `mnist.kmodel`，并自动生成 RT-AK 板端模型注册文件。

本阶段重点不是训练 MNIST 模型，而是跑通下面这条模型转换与 BSP 集成链路：

```text
mnist.tflite
    ↓
RT-AK Tools
    ↓
plugin_k210
    ↓
ncc / NNCase
    ↓
mnist.kmodel
    ↓
mnist_kmodel.c
    ↓
rt_ai_mnist_model.c / .h
    ↓
集成进 K210 RT-Thread BSP
```

---

## 2. 关键输入文件与工具

### 2.1 模型文件

```text
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\Models\mnist.tflite
```

`mnist.tflite` 是原始神经网络模型文件，作为 RT-AK K210 插件的输入模型。

---

### 2.2 K210 插件目录

```text
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210
```

该目录中包含 K210 平台相关的模型转换脚本、数据集样例、NNCase 工具和模型注册代码生成逻辑。

---

### 2.3 量化数据集

```text
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210\datasets\mnist_datasets
```

该数据集用于 `uint8` 量化校准。K210 如果希望使用 KPU 加速，一般需要将模型转换为量化后的 `kmodel`，因此需要提供校准数据集。

---

### 2.4 ncc / NNCase 工具

```text
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210\k_tools\ncc.exe
```

`ncc.exe` 是 NNCase 工具链中的模型转换工具，用于将 `tflite / onnx / caffe` 等模型转换为 K210 可执行的 `kmodel` 格式。

注意：

```text
ncc / NNCase：负责模型转换，生成 .kmodel
RISC-V GCC：负责编译 RT-Thread BSP，生成 rtthread.bin
```

两者不是同一个东西。

---

## 3. PowerShell 环境变量配置

先设置 RT-AK Tools、K210 BSP 和 RISC-V 交叉编译工具链路径：

```powershell
$RTAK_TOOLS = "C:\RT-AK\edge-ai\RT-AK\rt_ai_tools"
$BSP = "C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210"
$GCC = "C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\xpack-riscv-none-embed-gcc-8.3.0-1.2\bin"
```

将 Python 虚拟环境和 RISC-V GCC 加入当前 PowerShell 的 `Path`：

```powershell
$env:Path = "C:\RT-AK\.venv-rtak-k210\Scripts;$GCC;$env:Path"
$env:RTT_EXEC_PATH = $GCC
```

进入 RT-AK Tools 目录：

```powershell
cd $RTAK_TOOLS
```

---

## 4. 执行模型转换命令

### 4.1 多行版

```powershell
python aitools.py `
  --project=$BSP `
  --model=.\Models\mnist.tflite `
  --model_name=mnist `
  --platform=k210 `
  --embed_gcc=$GCC `
  --dataset=.\platforms\plugin_k210\datasets\mnist_datasets
```

### 4.2 一行版

```powershell
python aitools.py --project=$BSP --model=.\Models\mnist.tflite --model_name=mnist --platform=k210 --embed_gcc=$GCC --dataset=.\platforms\plugin_k210\datasets\mnist_datasets
```

参数含义：

```text
--project       指定 K210 RT-Thread BSP 工程路径
--model         指定输入模型文件
--model_name    指定模型名称，后续会影响生成文件名和注册模型名
--platform      指定目标平台，这里是 k210
--embed_gcc     指定 RISC-V 交叉编译工具链路径
--dataset       指定量化校准数据集路径
```

---

## 5. 生成结果

### 5.1 K210 插件目录下生成

```text
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210\mnist.kmodel
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210\convert_report.txt
```

含义：

```text
mnist.kmodel          K210 可执行模型文件
convert_report.txt    模型转换过程日志
```

---

### 5.2 BSP applications 目录下生成

```text
C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\applications\mnist_kmodel.c
C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\applications\rt_ai_mnist_model.c
C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\applications\rt_ai_mnist_model.h
```

实际检查结果：

```text
applications
├── mnist_kmodel.c
├── rt_ai_mnist_model.c
└── rt_ai_mnist_model.h
```

---

## 6. 生成文件作用理解

### 6.1 mnist.kmodel

`mnist.kmodel` 是 K210 平台可执行的模型文件，由 `ncc / NNCase` 从 `mnist.tflite` 转换而来。

它不是普通的训练模型文件，而是面向 K210 KPU 推理部署的模型格式。

---

### 6.2 mnist_kmodel.c

`mnist_kmodel.c` 是将 `mnist.kmodel` 二进制内容转换成 C 数组后的文件。

这样做的意义是：

```text
模型不依赖文件系统加载
模型作为固件的一部分参与编译链接
最终被打包进 rtthread.bin
板端启动后可直接从固件中访问模型数据
```

也就是说，K210 板端不需要额外从 SD 卡或 Flash 文件系统读取 `mnist.kmodel`，而是直接从固件镜像中获取模型数据。

---

### 6.3 rt_ai_mnist_model.c / rt_ai_mnist_model.h

这两个文件是 RT-AK 自动生成的模型注册文件。

它们的作用是把 `mnist` 模型注册到 RT-AK 的模型管理框架中，使板端程序能够通过统一接口找到并使用该模型。

板端启动时如果看到类似日志：

```text
[AI.I]register model mnist
```

说明：

```text
rt_ai_mnist_model.c 中的注册逻辑已经执行
mnist 模型已经被加入 RT-AK 模型管理框架
```

但需要注意：

```text
看到 register model mnist 只说明模型注册成功
不等价于模型已经完成一次推理
真正执行 MNIST 推理还需要后续应用代码调用模型接口
```

---

## 7. 当前阶段完成情况

本阶段已经完成：

```text
mnist.tflite
    ↓
RT-AK K210 插件
    ↓
ncc / NNCase 模型转换
    ↓
mnist.kmodel
    ↓
mnist_kmodel.c
    ↓
rt_ai_mnist_model.c / .h
    ↓
集成进 K210 RT-Thread BSP
```

当前结果说明 RT-AK 模型转换和 BSP 集成流程已经跑通。

---

## 8. 下一步：重新编译 BSP

进入 K210 BSP 工程目录：

```powershell
cd $BSP
```

确认交叉编译工具链环境变量：

```powershell
$env:RTT_EXEC_PATH
```

执行编译：

```powershell
scons -j 6
```

如果编译成功，通常会生成：

```text
rtthread.elf
rtthread.bin
```

其中：

```text
rtthread.elf    带符号信息的可执行文件，常用于调试
rtthread.bin    最终烧录到 K210 板端的固件文件
```

---

## 9. 下一步：烧录到 K210 板端

将生成的 `rtthread.bin` 通过 K-Flash 烧录到 K210 板子。

烧录后通过串口终端观察启动日志，重点确认是否出现：

```text
[AI.I]register model mnist
```

如果能看到该日志，说明：

```text
模型转换成功
模型 C 数组已被编译进固件
RT-AK 模型注册代码已执行
K210 BSP 已成功集成 MNIST 模型
```

---

## 10. 本阶段结论

本阶段完成的是“模型转换 + 模型注册 + BSP 集成”，不是完整推理 Demo。

准确表述为：

```text
使用 RT-AK K210 插件将 mnist.tflite 转换为 mnist.kmodel，
并自动生成 mnist_kmodel.c、rt_ai_mnist_model.c 和 rt_ai_mnist_model.h，
使 MNIST 模型作为固件资源被集成进 K210 RT-Thread BSP。
下一步需要重新编译 BSP，生成 rtthread.bin，并烧录到 K210 板端验证模型注册日志。
```
