# 00 环境配置与工具链问题

## 1. 实验目标

本次实验目标是基于 Windows 环境快速跑通 RT-AK K210 插件，将 MNIST 模型集成到 K210 RT-Thread BSP 中，并在板端看到模型注册日志。

本阶段重点不是训练模型，而是搭建完整工具链：

```text
Python 环境
RT-AK Tools
K210 插件
RISC-V 交叉编译工具链
SCons
K210 BSP
K-Flash
```

## 2. 实验环境

### 2.1 PC 环境

```text
OS: Windows
Python: 3.8，使用 uv 创建虚拟环境
Shell: PowerShell
Git: Git for Windows
```

### 2.2 目录结构

实际工程中使用过的主要目录：

```text
C:\RT-AK\edge-ai\RT-AK\rt_ai_tools
C:\RT-AK\sdk-bsp-k210\sdk-bsp-k210
C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\...
```

其中：

| 目录 / 工具        |        作用          |
| ----------------- | ------------------   |
| `rt_ai_tools`     | RT-AK PC 端工具      |
| `plugin_k210`     | K210 平台插件        |
| `sdk-bsp-k210`    | K210 RT-Thread BSP  |
| `xpack-riscv-gcc` | RISC-V 交叉编译工具链|

## 3. Git 与代理问题

最初 clone 插件仓库时出现 GitHub 连接失败：

```text
Failed to connect to github.com port 443 via 127.0.0.1
```

检查 Git 代理：

```powershell
git config --show-origin --get-regexp proxy
```

发现 `http.proxy` 和 `https.proxy` 端口不一致：

```text
http.proxy  http://127.0.0.1:7890
https.proxy http://127.0.0.1:7897
```

统一配置为当前代理端口：

```powershell
git config --global --unset-all http.proxy
git config --global --unset-all https.proxy

git config --global http.proxy http://127.0.0.1:7897
git config --global https.proxy http://127.0.0.1:7897
```

之后 clone 成功。

## 4. Python 与 SCons

使用 uv 创建 Python 3.8 虚拟环境后，发现环境内没有 pip：

```text
No module named pip
```

因此使用 uv 自带的 pip 兼容接口安装包：

```powershell
uv pip install scons
```

编译 K210 BSP 时出现 SCons 兼容性问题：

```text
TypeError: can only concatenate deque (not "list") to deque
```

原因是旧版 RT-Thread BSP 构建脚本和新版 SCons 的变量类型不兼容。

解决方式：降低 SCons 版本：

```powershell
uv pip uninstall scons
uv pip install "scons==4.4.0"
```

## 5. RISC-V 交叉编译工具链

实际检测到的工具链路径：

```text
C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\xpack-riscv-none-embed-gcc-8.3.0-1.2\bin
```

验证命令：

```powershell
$GCC = "C:\RT-AK\xpack-riscv-none-embed-gcc-8.3.0-1.2-win32-x64\xpack-riscv-none-embed-gcc-8.3.0-1.2\bin"

$env:Path = "$GCC;$env:Path"
$env:RTT_EXEC_PATH = $GCC

riscv-none-embed-gcc --version
```

输出：

```text
riscv-none-embed-gcc.exe (xPack GNU RISC-V Embedded GCC, 64-bit) 8.3.0
```

说明交叉编译工具链可用。

## 6. ncc.exe 运行库问题

执行 RT-AK 模型转换时，出现：

```text
Exception: Model convert to kmodel failed!!!
```

手动运行 `ncc.exe` 转换时发现：

```text
LASTEXITCODE = -1073741515
```

该问题最终通过安装 Visual C++ Redistributable 解决。之后 `ncc.exe` 可以正常运行，并生成 `mnist.kmodel`。

## 7. 阶段结论

本阶段完成：

```text
1. Git 可用
2. GitHub 代理可用
3. Python 3.8 虚拟环境可用
4. SCons 可用
5. RISC-V GCC 可用
6. ncc.exe 可用
7. K210 BSP 可编译
```

后续可以进入模型转换与 BSP 集成阶段。
