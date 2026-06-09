# 01 MNIST 模型转换流程

## 1. 目标

本阶段目标是使用 RT-AK K210 插件，将 `mnist.tflite` 转换成 K210 可运行的 `mnist.kmodel`，并自动生成 RT-AK 板端模型注册文件。

核心链路：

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
## 2. 关键输入
模型文件
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\Models\mnist.tflite
K210 插件
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210
量化数据集
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210\datasets\mnist_datasets
ncc 工具
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210\k_tools\ncc.exe
## 3. 执行转换命令

设置变量：

$RTAK_TOOLS = "C:\RT-AK\edge-ai\RT-AK\rt_ai_tools"
$BSP = "C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210"
$GCC = "C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\xpack-riscv-none-embed-gcc-8.3.0-1.2\bin"

$env:Path = "C:\RT-AK\.venv-rtak-k210\Scripts;$GCC;$env:Path"
$env:RTT_EXEC_PATH = $GCC

cd $RTAK_TOOLS

执行 RT-AK：

python aitools.py `
  --project=$BSP `
  --model=.\Models\mnist.tflite `
  --model_name=mnist `
  --platform=k210 `
  --embed_gcc=$GCC `
  --dataset=.\platforms\plugin_k210\datasets\mnist_datasets

一行版：

python aitools.py --project=$BSP --model=.\Models\mnist.tflite --model_name=mnist --platform=k210 --embed_gcc=$GCC --dataset=.\platforms\plugin_k210\datasets\mnist_datasets
## 4. 生成结果

K210 插件目录下生成：

platforms/plugin_k210/mnist.kmodel
platforms/plugin_k210/convert_report.txt

BSP applications 目录下生成：

applications/mnist_kmodel.c
applications/rt_ai_mnist_model.c
applications/rt_ai_mnist_model.h

实际检查结果：

C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\applications

mnist_kmodel.c
rt_ai_mnist_model.c
rt_ai_mnist_model.h
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools\platforms\plugin_k210

convert_report.txt
mnist.kmodel
## 5. 文件作用理解
mnist.kmodel

mnist.kmodel 是 K210 平台可执行的模型格式，由 ncc / NNCase 从 mnist.tflite 转换而来。

mnist_kmodel.c

mnist_kmodel.c 是将 mnist.kmodel 二进制内容转成 C 数组后的文件。

这样做的意义是：模型不需要从文件系统加载，而是直接作为固件的一部分被链接进 rtthread.bin。

rt_ai_mnist_model.c / .h

这两个文件是 RT-AK 自动生成的模型注册文件。

板端启动时看到：

[AI.I]register model mnist

说明该注册代码已经执行，mnist 模型已经被加入 RT-AK 模型管理框架中。

## 6. 当前阶段结论

本阶段完成了：

tflite 模型
    ↓
K210 kmodel
    ↓
C 数组
    ↓
RT-AK 模型注册文件
    ↓
集成进 RT-Thread BSP

下一步需要重新编译 BSP，并将生成的 rtthread.bin 烧录到 K210 板端。