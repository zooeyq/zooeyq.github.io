---
title: Linux 学习笔记（一）：文件描述符、文件 I/O 与缓冲区
tags:
  - Linux
  - Unix
  - C
  - 系统编程
  - 文件IO
categories:
  - 技术笔记
date: "2026-12-13T12:00:00+08:00"
permalink: 2026/12/13/linux-notes-01-file-io/
---


上 Linux 课时，我记下了不少关键词：`open` 返回 `int`、文件描述符、`oflag`、`errno`，还有“为什么总是返回 3”“`endl` 和 `\n` 有什么区别”。这些问题其实连在一起：程序通过什么对象访问文件，数据又经过哪些层次才到达终端或磁盘？

这一篇先把文件 I/O 的基础串起来，再用一个小程序验证。

<!-- more -->

## 一、这组笔记分成四篇

原始课堂记录中的部分知识点跨章节重复，这里按依赖关系重新整理。

| 篇次 | 主题 | 对应课堂记录 |
| --- | --- | --- |
| 第一篇 | 文件描述符、`open/read/write/close`、错误处理、标准输入输出、缓冲、编译 | 第一部分为主，提前补上第二部分的基础 I/O |
| 第二篇 | 用户与组、权限与 `umask`、`stat`、链接、空洞文件、目录操作、简易 `ls` | 第二部分和第四部分的文件系统内容 |
| 第三篇 | `pthread`、线程生命周期、互斥量、条件变量、取消、`volatile`、一次性初始化 | 第三部分和相关同步问题 |
| 第四篇 | `fork/exec/wait`、进程组与会话、终端、守护进程、信号、管道与 IPC、服务程序 | 第四部分的进程内容及 nginx、Apache、FastCGI |

本文命令在 **Linux 或已安装 Linux 发行版的 WSL 终端**中运行；普通 Windows PowerShell 和 MinGW 不能直接提供完整的 Linux 系统调用环境。主要示例使用 C，讨论 `cin/cout/endl` 时使用 C++。

## 二、程序、进程、PID 和文件描述符

**程序**是磁盘上的可执行文件，**进程**是程序运行时的实例。同一个程序可以同时运行多次，每个实例有各自的进程状态。

PID 是进程标识符，可以通过 `getpid()` 获取；文件描述符 `fd` 是进程访问已打开资源时使用的非负整数。两者解决不同的问题：PID 用来标识进程，fd 用来指定本次 I/O 的对象。

```text
进程 A：PID = 1000，fd = 3 → a.txt
进程 B：PID = 2000，fd = 3 → b.txt
```

不同进程里的同一个 fd 数字不一定指向同一个文件。普通文件、终端、管道和 socket 都可以通过 fd 访问，但支持的操作不完全相同，例如管道不能像普通文件一样随意定位。

课堂上的“句柄”可以理解为操作资源的间接标识。Linux 的 fd 是一种具体机制，不应直接等同于 Windows 的 `HANDLE`，也不是文件内容或内存地址。

## 三、0、1、2 是标准文件描述符

通常启动一个命令行程序时，它会继承三个已经打开的描述符：

| fd | `<unistd.h>` 中的宏 | C 标准流 | C++ 对应的常用流 |
| --- | --- | --- | --- |
| 0 | `STDIN_FILENO` | `stdin` | `std::cin` |
| 1 | `STDOUT_FILENO` | `stdout` | `std::cout` |
| 2 | `STDERR_FILENO` | `stderr` | `std::cerr`、`std::clog` |

原笔记里的“`cin0 cout1 cerr2`”是在记对应关系。准确地说，`cin`、`cout`、`cerr` 是 C++ 流对象，**不是整数 0、1、2**；`stdin` 等则是 C 的 `FILE *` 流。

标准流也不一定连接终端。Shell 可以在启动程序前重定向它们：

```bash
./demo < input.txt > output.txt 2> error.txt
./demo > all.txt 2>&1
```

第二条命令先让 fd 1 指向 `all.txt`，再让 fd 2 复制 fd 1 当前的指向。重定向按从左到右的顺序处理，所以交换两部分会改变结果。

从系统调用角度看，0、1、2 都可以用 `close()` 关闭。关闭后，相应数字可以被后续打开操作复用，库层的标准流对象却不会因此自动重建。要重定向输出，通常使用 Shell 或 `dup2()`，不要把“关闭标准输出”当成刷新缓冲区的方法。标准流的基础定义见 [stdio(3)](https://man7.org/linux/man-pages/man3/stdio.3.html)。

## 四、`open()` 为什么返回 `int`，又为什么常返回 3

常用声明可以写成：

```c
#include <fcntl.h>

int open(const char *path, int flags, ...);
```

`open()` 返回的是文件描述符，所以类型是 `int`。成功返回非负数，失败返回 `-1`。

内核分配的是**当前进程中最小的未使用描述符**。通常 0、1、2 已占用，第一个新打开的文件于是得到 3；若 0 已关闭，新打开的文件也可能得到 0。程序启动时可能还继承了其他 fd，因此不能假定一定从 3 开始。

这也解释了一个常见错误：

```c
int fd = open("notes.txt", O_RDONLY);

if (fd == -1) {           // 正确：0 也是合法 fd
    /* 处理失败 */
}

/* 不要写 if (fd)，也不要用 fd <= 0 判断失败。 */
```

这里的返回值不是“成功时返回 0”的状态码。不同函数的返回约定不同，必须分别查看手册。分配规则见 [open(2)](https://man7.org/linux/man-pages/man2/open.2.html)。

### 4.1 `oflag` 是打开标志参数

有些教材把参数命名为 `oflag`，Linux 手册通常写成 `flags`。它是形参名，不是另一个函数。

访问模式三选一：

| 模式 | 含义 |
| --- | --- |
| `O_RDONLY` | 只读 |
| `O_WRONLY` | 只写 |
| `O_RDWR` | 读写 |

不能把 `O_RDONLY | O_WRONLY` 当成读写模式。在 Linux 上 `O_RDONLY` 的值为 0，需要检查访问模式时，应先用 `O_ACCMODE` 提取。

其他常用标志可以用按位或组合：

| 标志 | 含义 |
| --- | --- |
| `O_CREAT` | 不存在时创建，需要提供权限参数 |
| `O_EXCL` | 配合 `O_CREAT`，要求新建；已存在则失败 |
| `O_TRUNC` | 对以可写方式打开的普通文件清空原有内容 |
| `O_APPEND` | 每次写入前定位到文件末尾 |
| `O_CLOEXEC` | 执行成功的 `exec` 时自动关闭此 fd |

```c
int fd = open("result.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
```

注意，这段代码会截断已有文件。`0644` 是八进制权限：所有者读写、组和其他用户只读；新建时还要受 `umask` 等因素影响，已有文件的权限不会被这个参数重新设置。第二篇再展开权限规则。各标志语义见 [open(2)](https://man7.org/linux/man-pages/man2/open.2.html)。

## 五、“共享 oflag”到底共享什么

要分清三层对象：

```text
进程的描述符表              内核中的打开文件描述              文件对象
fd 3 ───────────────┐
                    ├────→ A：偏移量、文件状态标志 ─────→ 同一个文件
fd 4（dup 得到）─────┘
fd 5（再次 open）─────────→ B：独立偏移量和状态标志 ─────→ 同一个文件
```

“打开文件描述”是 open file description，和整数 fd 所代表的“文件描述符”不是同一层。

`dup(fd)` 创建一个新 fd，引用同一个打开文件描述，所以两个 fd **共享文件偏移量和文件状态标志**，如 `O_APPEND`。普通 `fork()` 继承的对应描述符也有这种共享关系。

两次独立 `open()` 即使打开同一路径，通常也有各自的偏移量和状态标志，但访问的是同一个文件，写入仍可能互相影响。

`FD_CLOEXEC` 是每个 fd 自己的描述符标志，不属于共享的文件状态。普通 `dup()` 创建的新 fd 会清除此标志。`O_CREAT`、`O_TRUNC` 等决定打开动作，也不能笼统理解为“全部 oflag 都保存在共享对象里”。参见 [dup(2)](https://man7.org/linux/man-pages/man2/dup.2.html)。

例如，文件内容是 `abcdef`，通过 fd 3 读走 `ab` 后，再通过它的副本 fd 4 读取，会从 `c` 开始。关闭 fd 3 后，fd 4 仍可使用；只有关闭该资源的一个引用，并不代表其他引用失效。

重定向常用 `dup2(oldfd, newfd)`：成功后 `newfd` 指向 `oldfd` 对应的打开文件描述。目标原来已打开时，由 `dup2()` 完成关闭和复用，避免手写 `close(newfd); dup(oldfd);` 之间的竞争窗口。

## 六、`read()` 和 `write()` 返回的是实际字节数

```c
#include <unistd.h>

ssize_t read(int fd, void *buf, size_t count);
ssize_t write(int fd, const void *buf, size_t count);
```

`size_t` 是表示大小的无符号整数类型；`ssize_t` 是能表达 `-1` 的有符号整数类型。不能用 `size_t` 保存返回结果后再判断它小于 0。

### 6.1 读取结果的三种情况

在请求读取的字节数大于 0 时：

| 返回值 | 处理方式 |
| --- | --- |
| 大于 0 | 本次实际读到的字节数，可能少于请求值 |
| 等于 0 | 普通文件读到末尾；管道等对象有各自的结束条件 |
| 等于 -1 | 失败，读取 `errno` 判断原因 |

一次没读满不等于读完，EOF 也不是错误。`read()` 不会自动在末尾补字符串终止符 `\0`，因此不能把任意读取结果直接交给 `printf("%s", buf)`。需要原样输出时，传入实际字节数调用 `write()` 即可。接口行为见 [read(2)](https://man7.org/linux/man-pages/man2/read.2.html)。

### 6.2 写入也可能只完成一部分

`write(fd, buf, count)` 成功时也可能返回小于 `count` 的正数。程序必须从尚未写出的部分继续，不能默认“一次调用就写完”。

当返回 `-1` 且 `errno == EINTR` 时，下面的简单同步程序会重试；非阻塞 I/O 的 `EAGAIN` 则要等待就绪，不能机械地忙循环。`write()` 成功也不保证数据已经持久化到磁盘。参见 [write(2)](https://man7.org/linux/man-pages/man2/write.2.html)。

### 6.3 `void *`、`const` 和 `sizeof`

`void *` 表示未指定目标类型的对象指针。`read()` 接收可写内存；`write()` 的 `const void *` 表示函数通过这个指针读取数据，不修改源缓冲区。它们按字节工作，并不理解“这一段是字符串还是结构体”。

```c
char buf[4096];
/* 此处 sizeof buf 是整个数组的字节数。 */

void example(char buf[4096]) {
    /* 形参已调整为指针，此处 sizeof buf 是指针大小。 */
}
```

原笔记的“`sizeof` 用在宏”大概涉及数组长度宏：

```c
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))
```

它只适用于当前位置仍是数组的对象，不能用于指针，也不能用它计算字符串的有效长度。对普通定长对象，`sizeof` 通常不求值操作数；C 中变长数组等情况需要另看规则。

## 七、错误处理：先看返回值，再看 `errno`

`errno` 记录部分库函数和系统调用的错误原因，通过 `<errno.h>` 使用。它在多线程环境中是线程局部的，不应自己声明成一个全局变量。

```c
int fd = open("missing.txt", O_RDONLY);
if (fd == -1) {
    perror("open missing.txt");
}
```

`perror()` 根据当前 `errno` 向标准错误输出说明。常见错误名包括 `ENOENT`（路径不存在）、`EACCES`（权限不足）和 `EBADF`（无效描述符）。应使用符号名，不要依赖具体错误数字。

**不能单独通过 `errno != 0` 判断刚才是否失败。** 成功调用不负责把旧错误清零，甚至可能改变它。先检查该函数规定的失败返回值，再立即处理错误；若中间要调用其他函数，先保存 `int saved_errno = errno;`。也不是所有 API 都采用这一套约定，例如许多 pthread 函数直接返回错误码。依据见 [errno(3)](https://man7.org/linux/man-pages/man3/errno.3.html)。

## 八、缓冲区：`endl`、`\n` 与“清空”

### 8.1 `std::endl` 多做了一次刷新

```cpp
std::cout << "hello\n";              // 输出换行
std::cout << "hello" << std::endl;   // 输出换行，并刷新输出流
std::cout << "hello" << std::flush;  // 刷新，不换行
```

`\n` 是换行字符，`std::endl` 是流操纵器。需要普通换行时使用 `\n`；需要明确刷新时使用 `std::flush` 或 `std::endl`。换行在某些缓冲设置下也会触发刷新，但不能据此认为两种写法语义相同。循环中每次都用 `endl` 还可能增加开销。参见 [std::endl](https://en.cppreference.com/w/cpp/io/manip/endl.html)。

### 8.2 用户态缓冲和内核缓存

普通文件的常见输出路径可以概括为：

```text
printf / cout
     ↓
用户态库缓冲
     ↓ write
内核页缓存
     ↓ 文件系统与存储设备
持久化数据
```

C 标准流常见三种模式：全缓冲、行缓冲和无缓冲。Linux 上，连接终端的 `stdout` 通常行缓冲，重定向到普通文件后通常全缓冲；`stderr` 默认不使用全缓冲。配置可以改变这些行为。

“4K 缓冲”不是所有流的固定规则。应用数组大小、stdio 缓冲大小、内存页大小和文件系统块大小是不同概念；代码里写 `char buf[4096]` 只是选择一次最多处理多少字节。缓冲模式见 [setbuf(3)](https://man7.org/linux/man-pages/man3/setbuf.3.html)。

`read/write` 不经过 `FILE *` 的那层 stdio 缓冲，因此常被称为“不带缓冲的 I/O”；它们访问普通文件时通常仍经过内核缓存。不要把这个说法理解成绕过所有缓存。

### 8.3 “清空缓冲区”至少有三种意思

| 想做的事 | 常见方法 | 实际含义 |
| --- | --- | --- |
| 把输出库缓冲送出 | `fflush(stdout)`、`std::cout.flush()` | 推进库层输出 |
| 丢弃当前输入行的剩余内容 | `std::cin.ignore(...)` | 读取并丢弃输入字符 |
| 请求文件数据持久化 | `fsync(fd)` | 同步文件在内核中的修改到存储设备 |

刷新输出意味着把数据向下一层送，并非删除数据。`fflush()` 只刷新用户态库缓冲，不等价于磁盘同步；`close()` 同样不提供 `fsync()` 的持久化保证。见 [fflush(3)](https://man7.org/linux/man-pages/man3/fflush.3.html)。

如果用 `FILE *` 写普通文件并需要同步，应先检查 `fflush()`，再对底层描述符调用并检查 `fsync()`。新建或重命名文件若要保证目录项也持久化，还需要考虑同步所在目录。见 [fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html)。

不要用 `fflush(stdin)` 来清理终端输入：它没有可移植的这种语义，POSIX 对可定位输入文件的扩展也不适用于终端。C++ 中从数字输入切换到 `getline()` 时，可以这样处理行尾：

```cpp
#include <iostream>
#include <limits>
#include <string>

int main() {
    int age;
    if (!(std::cin >> age)) {
        std::cin.clear(); // 清除失败状态，不会丢弃字符
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        return 1;
    }

    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    std::string name;
    std::getline(std::cin, name);
}
```

这里的 `ignore()` 可能等待输入，作用是丢弃到换行符为止的内容，不是瞬间清掉所有未来输入。`clear()` 只重置流状态，两者不能互相替代。

## 九、完整示例：读取文件并写到标准输出

下面实现一个简化版 `cat`，保存为 `show_file.c`。它只接收一个文件路径，面向阻塞 I/O，包含错误检查、短写处理和资源关闭。

```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

static int write_all(int fd, const char *buf, size_t len) {
    while (len > 0) {
        ssize_t n = write(fd, buf, len);
        if (n == -1) {
            if (errno == EINTR) {
                continue;
            }
            return -1;
        }
        if (n == 0) {
            errno = EIO; // 防止无进展时无限循环
            return -1;
        }
        buf += n;
        len -= (size_t)n;
    }
    return 0;
}

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Usage: %s FILE\n", argv[0]);
        return 1;
    }

    int fd = open(argv[1], O_RDONLY);
    if (fd == -1) {
        perror("open");
        return 1;
    }

    int status = 0;
    char buf[4096];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof buf);
        if (n == 0) {
            break;
        }
        if (n == -1) {
            if (errno == EINTR) {
                continue;
            }
            perror("read");
            status = 1;
            break;
        }
        if (write_all(STDOUT_FILENO, buf, (size_t)n) == -1) {
            perror("write");
            status = 1;
            break;
        }
    }

    if (close(fd) == -1) {
        perror("close");
        status = 1;
    }
    return status;
}
```

注意 `sizeof buf` 是容量，`n` 才是本次有效数据长度。文件读到最后一块时经常不足 4096 字节，只能写出实际读到的部分。

在 Linux 上编译和运行：

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O0 -g show_file.c -o show_file
printf 'hello Linux\nsecond line\n' > sample.txt
./show_file sample.txt
./show_file sample.txt > copied.txt
cmp sample.txt copied.txt
./show_file ./a-file-that-does-not-exist
echo $?
```

预期：正常输出两行文本；`cmp` 无输出且退出码为 0 表示一致；不存在的文件会输出错误说明，程序退出码为 1。这里列的是供读者运行的验证步骤。

`return 0` 表示本例程序正常退出，`return 1` 表示失败；这属于进程退出状态，不能与 `open()` 返回的 fd 混在一起。

## 十、“精简编译”可能指什么

原记录只有“精简编译？”四个字，不能确定当时是在问缩短命令，还是缩小可执行文件。两种情况分别处理。

学习和调试时，保留警告与调试信息：

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O0 -g show_file.c -o show_file
```

需要一个较小的发布版本时，可以尝试：

```bash
gcc -std=c11 -Wall -Wextra -Os -s show_file.c -o show_file_small
```

`-Os` 优先考虑代码体积，`-s` 去掉符号信息，会降低调试便利性；实际大小要测量，不能保证每个程序都更小。参数依据见 GCC 的[优化选项](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)和[链接选项](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html)。想缩短命令则可以使用 Makefile，把固定参数写进构建规则。

`gcc` 编译 C，`g++` 编译 C++；包含 `std::cout` 的 `.cpp` 示例使用后者：

```bash
g++ -std=c++17 -Wall -Wextra demo.cpp -o demo
```

## 十一、回到课堂上的问题

| 原记录 | 整理后的回答 |
| --- | --- |
| `endl、\n 换行区别？` | `endl` 换行并刷新，`\n` 本身只表示换行 |
| `清空缓存区？` | 先区分刷新输出、丢弃输入和同步磁盘；术语应按具体层次使用 |
| `oflag` | `open()` 的打开标志参数，不是独立 API |
| `进程、pid、句柄、fd` | 进程是运行实例，PID 标识进程，fd 标识该进程持有的打开资源引用 |
| `open 函数返回 int` | 返回整数 fd；成功非负，失败 `-1` |
| `共享 oflag？` | 共享打开文件描述时，共享偏移量和文件状态标志；每个 fd 的标志另算 |
| `errno` | 在调用报告失败后读取，不能把残留值当作本次失败证据 |
| `cin0、cout1、cerr2` | 应记为标准流与 fd 0、1、2 的通常对应关系 |
| `可以关闭？` | 可以关闭标准 fd，但会影响相应 I/O，数字还可能被复用 |
| `返回0，1，2，3？返回3？` | `open()` 使用最小空闲 fd，所以 3 常见，0、1、2 也可能合法 |
| `精简编译？` | 可能是构建命令简化或体积优化，原记录不足以确定 |
| `4k缓冲` | 4096 可以是示例数组容量，不代表所有缓冲固定为 4 KiB |

下一篇继续讨论文件本身：权限怎样计算，硬链接为什么能让一个文件出现在两个目录里，以及 `lseek()` 如何产生空洞文件。
