# xv6-labs-2022 · Util 实验

> 运行环境：Ubuntu 24.04

## 项目简介

本仓库是 MIT 6.S081 / 6.1810《操作系统工程》课程实验 **xv6-labs-2022** 的 `util` 分支实现。

xv6 是 Dennis Ritchie 与 Ken Thompson 所著 Unix Version 6（v6）的现代重实现，沿用 v6 的结构与风格，但面向现代 RISC-V 多处理器平台，使用 ANSI C 编写。

本分支在原始 xv6 基础上完成了 util 实验的五个用户态程序：`sleep`、`pingpong`、`primes`、`find`、`xargs`。

## 实验内容

| 程序 | 功能 | 分值 |
| --- | --- | --- |
| `sleep` | 调用 `sleep` 系统调用暂停指定 tick 数 | 20 |
| `pingpong` | 使用两个管道在父子进程间传递一个字节 | 20 |
| `primes` | 用管道与 `fork` 实现并发素数筛 | 20 |
| `find` | 递归查找指定目录下名称匹配的文件 | 20 |
| `xargs` | 从标准输入逐行读取参数并执行命令 | 19 |
| `time` | 记录实验耗时（`time.txt`） | 1 |

评分脚本为 `grade-lab-util`，总分 100 分。

## 目录结构

```
.
├── conf/lab.mk        # 指定当前实验分支（LAB=util）
├── kernel/            # 内核源码
├── user/              # 用户态程序与库
│   ├── sleep.c        # 实验一
│   ├── pingpong.c     # 实验二
│   ├── primes.c       # 实验三
│   ├── find.c         # 实验四
│   ├── xargs.c        # 实验五
│   └── xargstest.sh   # xargs 测试脚本
├── mkfs/              # 文件系统镜像制作工具
├── grade-lab-util     # util 实验评分脚本
├── gradelib.py        # 评分框架
├── Makefile           # 构建、运行与评分入口
├── time.txt           # 实验耗时
└── README
```

## 环境准备

在 Ubuntu 24.04 上安装 RISC-V 工具链与 QEMU：

```bash
sudo apt update
sudo apt install -y git build-essential gdb-multiarch \
    qemu-system-misc gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu
```

> 若使用其他发行版，请安装 `riscv64-unknown-elf-` 或 `riscv64-linux-gnu-` 前缀的 GCC/binutils，以及支持 `riscv64-softmmu` 的 QEMU。Makefile 会自动探测工具链前缀，也可通过 `make TOOLPREFIX=...` 手动指定。

## 编译与运行

```bash
make qemu          # 编译内核与文件系统镜像，并在 QEMU 中启动 xv6
```

进入 xv6 shell 后可运行实验程序：

```sh
$ sleep 10
$ pingpong
$ primes
$ find . b
$ echo hello | xargs echo
```

退出 QEMU：先按 `Ctrl-a`，再按 `x`。

调试模式：

```bash
make qemu-gdb      # 启动 QEMU 并等待 GDB 连接
# 在另一个终端运行 gdb，会自动加载 .gdbinit
```

## 测试与评分

```bash
make grade         # 清理后运行 grade-lab-util
```

或直接运行评分脚本：

```bash
./grade-lab-util
```

评分项包括：`sleep` 无参数、`sleep` 正常返回、`sleep` 触发系统调用、`pingpong`、`primes`、`find`（当前目录与递归）、`xargs` 以及 `time`。

## 实现说明

### sleep

`sleep` 接收一个 tick 数参数，调用 xv6 的 `sleep` 系统调用。参数个数不为 1 时打印用法并以非零状态退出。

### pingpong

创建两个管道 `p1`（父 → 子）与 `p2`（子 → 父），`fork` 后父子进程分别关闭不使用的读写端，通过管道传递一个字节，并各自打印 `received ping` / `received pong`。

### primes

采用并发素数筛：父进程向管道写入 2~35，子进程读取第一个数作为素数并打印，再创建新管道与子进程，把不能被该素数整除的数传给下一级，逐级递归直到输入耗尽。

### find

递归遍历目录树，跳过 `.` 与 `..`，对每个普通文件比较文件名是否与目标一致，匹配则输出完整路径。路径缓冲区长度受 `DIRSIZ` 与 512 字节限制。

### xargs

从标准输入逐字节读取，以换行符分隔参数；每读到一行，将其追加到命令行参数末尾，`fork` 后 `exec` 执行目标命令并 `wait` 等待结束。单行长度上限为 1024 字节。

## 注意事项

- 管道使用完毕后应及时关闭不用的读写端，否则 `read` 可能永久阻塞。
- `find` 递归时注意路径长度，避免缓冲区溢出。
- `xargs` 的参数数组受 `MAXARG` 限制，需防止越界。

## 许可证与致谢

xv6 代码版权归 Frans Kaashoek、Robert Morris 与 Russ Cox（MIT）所有，遵循 MIT 许可证，详见 `LICENSE`。

xv6 受 John Lions 的《Commentary on UNIX 6th Edition》启发，更多资料见 <https://pdos.csail.mit.edu/6.828/>。
