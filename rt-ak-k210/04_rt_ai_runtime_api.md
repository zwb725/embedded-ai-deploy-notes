# 04 RT-AK Runtime API 学习

## 1. 当前状态

当前已经完成：

```text
mnist.tflite
    ↓
mnist.kmodel
    ↓
mnist_kmodel.c
    ↓
rt_ai_mnist_model.c / .h
    ↓
rtthread.bin
    ↓
K210 板端启动
    ↓
[AI.I]register model mnist

串口输出：

[AI.I]register model mnist
msh >Hello RT-Thread!

这说明模型已经注册成功，但还没有真正执行推理。

当前 main.c 只做了：

int main(void)
{
    rt_kprintf("Hello RT-Thread!\r\n");

    return 0;
}
## 2. 模型注册与模型推理的区别

需要区分两个阶段：

模型注册成功
    ≠
模型已经执行推理

当前完成的是：

RT-AK 自动生成模型注册代码
    ↓
系统启动时执行注册
    ↓
串口打印 [AI.I]register model mnist

下一步要做的是应用层调用：

rt_ai_find()
    ↓
rt_ai_init()
    ↓
rt_ai_run()
    ↓
rt_ai_output()
    ↓
解析输出并打印 pred
## 3. API 理解
rt_ai_find

作用：通过模型名查找已注册模型。

类比：

ONNX Runtime 创建/查找 session
TensorRT 反序列化 engine 后得到上下文

示意：

rt_ai_t model = rt_ai_find("mnist");
rt_ai_init

作用：初始化模型运行环境，并绑定输入 buffer。

示意：

rt_ai_init(model, input_buffer);
rt_ai_run

作用：执行一次模型推理。

示意：

rt_ai_run(model, ai_done, RT_NULL);
rt_ai_output

作用：获取模型输出。

示意：

float *output = (float *)rt_ai_output(model, 0);
## 4. 下一步实验目标

目标串口输出：

RT-AK K210 mnist app start
find model mnist ok
init model ok
run model ok
pred: x
## 5. 第一步：只验证 rt_ai_find

先不要直接跑完整推理，先验证应用层能否找到模型。

计划将 main.c 改成：

#include <rtthread.h>
#include <stdio.h>

#include "rt_ai.h"
#include "rt_ai_mnist_model.h"

int main(void)
{
    rt_kprintf("RT-AK K210 mnist app start\r\n");

    rt_ai_t model = rt_ai_find("mnist");

    if (model == RT_NULL)
    {
        rt_kprintf("find model mnist failed\r\n");
    }
    else
    {
        rt_kprintf("find model mnist ok\r\n");
    }

    while (1)
    {
        rt_thread_mdelay(1000);
    }

    return 0;
}

如果编译时找不到 rt_ai.h 或 rt_ai_t，需要先在 BSP 中搜索真实头文件位置：

Select-String -Path .\applications\*.c,.\applications\*.h,.\packages\**\*.h,.\packages\**\*.c -Pattern "rt_ai_find|rt_ai_init|rt_ai_run|rt_ai_output|rt_ai_t" -ErrorAction SilentlyContinue
## 6. 第二步：固定输入数组推理

等 rt_ai_find("mnist") 成功后，再接入固定 MNIST 输入数组。

推理流程：

准备 MNIST 输入数组
    ↓
rt_ai_find("mnist")
    ↓
rt_ai_init(model, input)
    ↓
rt_ai_run(model, callback, RT_NULL)
    ↓
rt_ai_output(model, 0)
    ↓
遍历 10 类输出
    ↓
打印 pred

MNIST 是 0 到 9 的数字分类任务，因此输出通常对应 10 个类别。

## 7. 当前阶段结论

RT-AK 板端 Runtime 的核心是：

模型注册表
    ↓
通过名称查找模型
    ↓
初始化输入
    ↓
执行推理
    ↓
获取输出

这和 PC / GPU 侧部署框架具有相似抽象：

RT-AK	ONNX Runtime / TensorRT 类比
rt_ai_find	获取模型句柄 / session
rt_ai_init	初始化输入和运行上下文
rt_ai_run	执行一次推理
rt_ai_output	获取输出 tensor
plugin_k210	平台适配插件
ncc / NNCase	模型转换器
kmodel	目标平台模型格式

下一步重点是写 main.c，完成真正的 MNIST 推理。