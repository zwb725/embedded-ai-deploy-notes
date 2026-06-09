# Embedded AI Deploy Notes

本仓库记录嵌入式 AI 部署、RTOS、模型转换、边缘推理优化相关学习与实验过程。

当前重点：

- RT-AK + K210 模型部署
- RT-Thread BSP 编译与串口调试
- ONNX / RKNN / TensorRT 部署链路
- 边缘 AI 推理优化与工程化实践

## 已完成实验

### RT-AK K210 MNIST 部署闭环

完成内容：

- 搭建 Windows + Python 3.8 + SCons + RISC-V GCC 环境
- 拉取并配置 RT-AK K210 插件
- 使用 ncc / NNCase 将 `mnist.tflite` 转换为 `mnist.kmodel`
- 自动生成 `mnist_kmodel.c` 与 `rt_ai_mnist_model.c/h`
- 集成 K210 BSP 并编译生成 `rtthread.bin`
- 修复 console 从 `uarths` 到 `uart1` 的适配问题
- 板端串口观察到模型注册日志：`[AI.I]register model mnist`

## 目录

- [环境配置](./rt-ak-k210/00_env_setup.md)
- [MNIST 模型转换](./rt-ak-k210/01_mnist_model_convert.md)
- [BSP 编译与烧录](./rt-ak-k210/02_bsp_build_and_flash.md)
- [UART Console 适配问题](./rt-ak-k210/03_uart_console_fix.md)
- [RT-AK Runtime API 学习](./rt-ak-k210/04_rt_ai_runtime_api.md)