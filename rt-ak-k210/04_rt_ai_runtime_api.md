# 04 RT-AK Runtime API 学习

## 1. 当前状态

当前已经完成以下链路：

```text id="aqy97n"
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
```

当前串口输出：

```text id="zq2icz"
[AI.I]register model mnist
msh >Hello RT-Thread!
```

这说明：

```text id="vmb11x"
1. K210 RT-Thread BSP 已经启动
2. UART1 console 已经适配成功
3. RT-AK 自动生成的模型注册代码已经执行
4. mnist 模型已经被注册进 RT-AK 模型管理框架
```

但需要注意：

```text id="ntfp1i"
模型注册成功
    ≠
模型已经执行推理
```

当前 `main.c` 只做了：

```c id="utmh6o"
int main(void)
{
    rt_kprintf("Hello RT-Thread!\r\n");

    return 0;
}
```

因此，当前还没有真正调用 RT-AK Runtime API 执行 MNIST 推理。

---

## 2. 模型注册与模型推理的区别

需要区分两个阶段。

### 2.1 模型注册阶段

当前已经完成的是：

```text id="m82zin"
RT-AK 自动生成模型注册代码
    ↓
系统启动时执行 rt_ai_mnist_model_init()
    ↓
调用 rt_ai_register()
    ↓
将 mnist 模型挂入 RT-AK 模型链表
    ↓
串口打印 [AI.I]register model mnist
```

该阶段的作用是让 RT-AK 框架知道：

```text id="pzjdz8"
系统中存在一个名为 mnist 的模型
```

但此时还没有：

```text id="jvdj91"
准备输入数据
初始化推理环境
启动 KPU 推理
读取输出结果
打印分类结果
```

---

### 2.2 模型推理阶段

下一步要做的是应用层调用 RT-AK Runtime API：

```text id="hm9viu"
rt_ai_find()
    ↓
rt_ai_init()
    ↓
准备输入数据
    ↓
rt_ai_run()
    ↓
rt_ai_output()
    ↓
解析 10 类输出
    ↓
打印 pred
```

目标是让串口最终输出类似：

```text id="sh71l8"
RT-AK K210 mnist app start
find model mnist ok
init model ok
run model ok
pred: x
```

---

## 3. RT-AK Runtime API 理解

### 3.1 rt_ai_find()

作用：通过模型名查找已经注册的模型句柄。

示意代码：

```c id="pifsdn"
rt_ai_t model = rt_ai_find("mnist");
```

更推荐使用自动生成的模型名宏：

```c id="ufiltk"
rt_ai_t model = rt_ai_find(RT_AI_MNIST_MODEL_NAME);
```

返回值含义：

```text id="z7w7zq"
返回非空：找到模型
返回空指针：模型未注册或模型名不匹配
```

工程理解：

```text id="aez9rf"
rt_ai_find()
    不是执行推理
    不是加载 kmodel 文件
    不是创建模型
    而是从 RT-AK 模型注册链表中查找模型句柄
```

类比 PC / GPU 侧部署框架：

```text id="ijs4gd"
RT-AK rt_ai_find()
    ≈
通过模型名拿到已注册模型对象 / 模型句柄
```

不要把它强行类比为 ONNX Runtime 的 `InferenceSession` 创建。更准确地说，它只是“查找已经注册好的模型对象”。

---

### 3.2 rt_ai_init()

作用：初始化模型运行环境。

示意代码：

```c id="ovczt4"
rt_ai_init(model, work_buffer);
```

对不同后端来说，`rt_ai_init()` 的第二个参数含义可能略有差异：

```text id="j4askr"
通用 RT-AK API：通常传入模型运行时 buffer
K210 插件示例：可能直接传入输入数据 buffer，例如 IMG9_CHW
```

因此，在 K210 实验中不要死记：

```text id="tcziix"
rt_ai_init(model, input_buffer)
```

更准确的理解是：

```text id="avgk0k"
rt_ai_init()
    ↓
调用后端 init 接口
    ↓
准备模型运行所需资源
    ↓
建立输入、输出、运行时上下文
```

如果编译时发现参数类型不匹配，应以当前 BSP 中真实的 `rt_ai.h` 和 K210 插件示例为准。

---

### 3.3 rt_ai_run()

作用：执行一次模型推理。

示意代码：

```c id="rhhdsx"
rt_ai_run(model, ai_done, RT_NULL);
```

参数含义：

```text id="mibzaa"
model      模型句柄
ai_done    推理完成回调函数
RT_NULL    传给回调函数的参数
```

工程理解：

```text id="g6hxx4"
rt_ai_run()
    ↓
调用后端 run 接口
    ↓
启动模型推理
    ↓
推理完成后调用 callback
```

在 K210 上，后端最终会调用 K210 / NNCase / KPU 相关运行逻辑。

---

### 3.4 rt_ai_output()

作用：获取模型输出 buffer。

示意代码：

```c id="tcmlfi"
float *output = (float *)rt_ai_output(model, 0);
```

其中：

```text id="f146u5"
0 表示第 0 个输出 tensor
MNIST 通常只有一个输出
输出通常对应 0 到 9 共 10 个类别
```

之后需要遍历 10 个输出值，找到最大值对应的类别：

```c id="l9ydwv"
int pred = 0;

for (int i = 1; i < 10; i++)
{
    if (output[i] > output[pred])
    {
        pred = i;
    }
}
```

---

### 3.5 rt_ai_input()

RT-AK 还提供 `rt_ai_input()` 用于获取输入 buffer 地址。

示意：

```c id="ifns8u"
void *input = rt_ai_input(model, 0);
```

部分示例代码也会直接访问：

```c id="dmxnnq"
model->input[0]
```

但从工程封装角度看，更推荐优先使用 API，而不是直接访问结构体内部成员。

不过当前 K210 插件示例可能比较老，实际能否使用 `rt_ai_input()`，需要以当前 `rt_ai.h` 和 BSP 编译结果为准。

---

## 4. 当前阶段实验策略

不要一上来直接写完整推理代码。

建议分两步：

```text id="wpr9sk"
第一步：只验证 rt_ai_find()
第二步：再加入 rt_ai_init() / rt_ai_run() / rt_ai_output()
```

原因是：

```text id="uub21v"
如果一开始直接写完整推理，出错点太多
可能是头文件问题
可能是模型名问题
可能是 buffer 类型问题
可能是输入数据格式问题
可能是 KPU 后端初始化问题
可能是输出解析问题
```

先验证 `rt_ai_find()`，可以确认应用层代码已经能够访问 RT-AK 模型注册表。

---

## 5. 第一步：只验证 rt_ai_find()

### 5.1 修改 main.c

先将 `main.c` 改成只验证模型查找：

```c id="eqhkc5"
#include <rtthread.h>

#include "rt_ai.h"
#include "rt_ai_mnist_model.h"

int main(void)
{
    rt_ai_t model = RT_NULL;

    rt_kprintf("RT-AK K210 mnist app start\r\n");

    model = rt_ai_find(RT_AI_MNIST_MODEL_NAME);

    if (model == RT_NULL)
    {
        rt_kprintf("find model %s failed\r\n", RT_AI_MNIST_MODEL_NAME);
    }
    else
    {
        rt_kprintf("find model %s ok\r\n", RT_AI_MNIST_MODEL_NAME);
    }

    while (1)
    {
        rt_thread_mdelay(1000);
    }

    return 0;
}
```

这里使用：

```c id="mb6e40"
RT_AI_MNIST_MODEL_NAME
```

而不是直接写：

```c id="ssneng"
"mnist"
```

原因是：

```text id="fhygr1"
RT_AI_MNIST_MODEL_NAME 来自 rt_ai_mnist_model.h
它和 RT-AK 自动生成的模型注册名保持一致
可以避免手写字符串出错
```

---

### 5.2 重新编译

进入 BSP 目录：

```powershell id="qbbsup"
cd C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210
```

重新编译：

```powershell id="x87s92"
scons -j 6
```

如果编译成功，重新烧录：

```text id="qybrpl"
C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210\rtthread.bin
```

---

### 5.3 预期串口输出

烧录后按 RESET，预期看到：

```text id="qgyegz"
[AI.I]register model mnist
RT-AK K210 mnist app start
find model mnist ok
```

如果看到：

```text id="ih6kf1"
find model mnist ok
```

说明：

```text id="yt4vrr"
1. rt_ai_mnist_model.c 的注册代码已经执行
2. RT_AI_MNIST_MODEL_NAME 和注册名一致
3. 应用层 main.c 能够成功调用 RT-AK Runtime API
4. rt_ai_find() 能够从模型链表中找到 mnist 模型句柄
```

这一步成功后，再进入完整推理。

---

## 6. 如果编译找不到 rt_ai.h / rt_ai_t

如果出现类似错误：

```text id="vjj77w"
fatal error: rt_ai.h: No such file or directory
unknown type name 'rt_ai_t'
implicit declaration of function 'rt_ai_find'
```

先在 BSP 中搜索真实文件和 API 位置：

```powershell id="hz9axf"
Select-String -Path .\applications\*.c,.\applications\*.h,.\packages\**\*.h,.\packages\**\*.c -Pattern "rt_ai_find|rt_ai_init|rt_ai_run|rt_ai_output|rt_ai_t" -ErrorAction SilentlyContinue
```

也可以搜索头文件：

```powershell id="dwntao"
Get-ChildItem -Recurse -Filter rt_ai.h
```

如果 `rt_ai.h` 存在但编译找不到，说明可能是：

```text id="yvsr1j"
头文件路径没有加入 SConscript
```

此时需要检查：

```text id="xx0r3m"
applications/SConscript
packages/SConscript
rt_ai_lib 所在目录
```

确认 RT-AK Lib 的头文件目录是否被加入编译 include path。

---

## 7. 第二步：固定输入数组推理

等 `rt_ai_find()` 验证成功后，再接入固定 MNIST 输入数组。

完整推理流程：

```text id="scw40s"
准备 MNIST 输入数组
    ↓
rt_ai_find(RT_AI_MNIST_MODEL_NAME)
    ↓
rt_ai_init()
    ↓
拷贝或绑定输入数据
    ↓
rt_ai_run()
    ↓
rt_ai_output()
    ↓
遍历 10 类输出
    ↓
打印 pred
```

MNIST 是 0 到 9 的手写数字分类任务，因此输出通常对应 10 个类别：

```text id="ohm4od"
output[0]  数字 0 的得分
output[1]  数字 1 的得分
output[2]  数字 2 的得分
...
output[9]  数字 9 的得分
```

最终预测类别就是得分最大的索引：

```text id="gd2sw4"
pred = argmax(output[0..9])
```

---

## 8. 固定输入推理代码框架

下面是下一步可以尝试的代码框架。

注意：不同 RT-AK / K210 插件版本中，`rt_ai_init()` 的第二个参数和输入 buffer 处理方式可能不同。如果编译报类型错误，需要以你本地 `rt_ai.h` 和官方 K210 示例为准微调。

```c id="ni0ylo"
#include <rtthread.h>
#include <string.h>

#include "rt_ai.h"
#include "rt_ai_mnist_model.h"

/*
 * TODO:
 * 后续需要替换为真实 MNIST 输入数据。
 * 输入尺寸和类型要以 rt_ai_mnist_model.h 中的宏为准。
 */
static rt_ai_buffer_t mnist_input[RT_AI_MNIST_IN_1_SIZE_BYTES];

static void ai_done(void *arg)
{
    rt_kprintf("ai run done\r\n");
}

int main(void)
{
    rt_ai_t model = RT_NULL;
    int result = 0;

    rt_kprintf("RT-AK K210 mnist app start\r\n");

    model = rt_ai_find(RT_AI_MNIST_MODEL_NAME);
    if (model == RT_NULL)
    {
        rt_kprintf("find model %s failed\r\n", RT_AI_MNIST_MODEL_NAME);
        return -1;
    }

    rt_kprintf("find model %s ok\r\n", RT_AI_MNIST_MODEL_NAME);

    /*
     * K210 官方示例中，rt_ai_init() 第二个参数可能直接传入输入数据。
     * 如果当前版本要求 work_buffer，则需要按 rt_ai_mnist_model.h 中的宏分配 work_buffer。
     */
    result = rt_ai_init(model, (rt_ai_buffer_t *)mnist_input);
    if (result != 0)
    {
        rt_kprintf("init model failed, result = %d\r\n", result);
        return -1;
    }

    rt_kprintf("init model ok\r\n");

    result = rt_ai_run(model, ai_done, RT_NULL);
    if (result != 0)
    {
        rt_kprintf("run model failed, result = %d\r\n", result);
        return -1;
    }

    rt_kprintf("run model ok\r\n");

    float *output = (float *)rt_ai_output(model, 0);
    if (output == RT_NULL)
    {
        rt_kprintf("get output failed\r\n");
        return -1;
    }

    int pred = 0;
    for (int i = 1; i < 10; i++)
    {
        if (output[i] > output[pred])
        {
            pred = i;
        }
    }

    rt_kprintf("pred: %d\r\n", pred);

    while (1)
    {
        rt_thread_mdelay(1000);
    }

    return 0;
}
```

---

## 9. 当前阶段结论

RT-AK 板端 Runtime 的核心抽象是：

```text id="tgiwyy"
模型注册表
    ↓
通过名称查找模型
    ↓
初始化模型运行环境
    ↓
准备输入数据
    ↓
执行推理
    ↓
获取输出结果
```

可以总结为：

```text id="8ih9pq"
register 只是让框架知道模型存在
find 是拿到模型句柄
init 是准备运行环境
run 是真正执行推理
output 是读取推理结果
```

和 PC / GPU 侧部署框架的类比关系如下：

| RT-AK              | ONNX Runtime / TensorRT 类比 |
| ------------------ | -------------------------- |
| `rt_ai_register()` | 模型对象注册到运行时管理表              |
| `rt_ai_find()`     | 获取已注册模型句柄                  |
| `rt_ai_init()`     | 初始化运行上下文 / 后端资源            |
| `rt_ai_run()`      | 执行一次推理                     |
| `rt_ai_output()`   | 获取输出 tensor                |
| `plugin_k210`      | K210 平台后端适配插件              |
| `ncc / NNCase`     | 模型转换器                      |
| `kmodel`           | K210 平台模型格式                |

---

## 10. 本阶段准确表述

本阶段可以这样总结：

```text id="mjgf6n"
当前已经通过 RT-AK K210 插件完成 mnist 模型转换、BSP 集成和模型注册。
串口中的 [AI.I]register model mnist 说明模型已经进入 RT-AK 注册表，
但 main.c 当前只打印 Hello RT-Thread，并没有执行推理。
下一步需要在应用层调用 rt_ai_find、rt_ai_init、rt_ai_run 和 rt_ai_output，
先验证能否通过 rt_ai_find 找到 mnist 模型，再逐步接入固定 MNIST 输入数组，
最终解析 10 类输出并打印 pred。
```

下一步实验目标：

```text id="z1s8ym"
RT-AK K210 mnist app start
find model mnist ok
init model ok
run model ok
pred: x
```
