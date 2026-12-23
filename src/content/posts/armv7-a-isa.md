---
title: "ARMv7-A 指令体系全解：数据处理、访存、分支与同步"
commentId: "post:armv7-a-isa"
published: "2026-04-05 16:20:00 +08:00"
updated: 2026-12-23
description: "我用 GCC 16.2.0 为 i.MX6ULL 的 Cortex-A7 内核编译了一组小程序，在 QEMU 11.1.2 里逐条看指令改了哪些寄存器、标志位和内存。读完能看懂编译器生成的 ARM 反汇编。"
category: Note
tags:
  - ARM
  - Assembly
  - i.MX6ULL
draft: false
comment: true
---

i.MX6ULL 的内核是 ARM Cortex-A7，架构是 ARMv7-A。我想做到这样一件事：在它的反汇编里随便指一条指令，都能说出执行之后哪些寄存器、标志位和内存变了。于是我写了一个函数，把数组里的正数加起来，GCC 给出的循环只有 5 条指令：

```text
  14:	e4932004 	ldr	r2, [r3], #4
  18:	e3520000 	cmp	r2, #0
  1c:	c0800002 	addgt	r0, r0, r2
  20:	e1530001 	cmp	r3, r1
  24:	1afffffa 	bne	14 <sum_positive+0x14>
```

C 代码里的 `if (a[i] > 0)` 没有变成跳转，它缩成了 `addgt` 末尾的两个字母。`i++` 也没有自己的加法指令，它藏在 `ldr` 方括号外面的 `#4` 里。这篇从这个循环出发，把每种写法都编译、运行一遍，再补上循环里没有的函数调用、系统调用和原子操作。

## 环境

- 主机：x86-64，NixOS，Linux 6.18.70
- 交叉工具链：GCC 16.2.0，Binutils 2.46，目标是 `armv7l-unknown-linux-gnueabihf`
- 模拟器：QEMU 11.1.2，用 `qemu-arm` 运行 ARM 的 Linux 程序，用 `qemu-system-arm` 模拟整块 i.MX6UL 开发板

i.MX6UL 和 i.MX6ULL 用的都是 Cortex-A7，Linux 源码里的 `imx6ull.dtsi` 直接包含 `imx6ul.dtsi`。我没有在真板子上跑这些程序。QEMU 能告诉我指令的结果，不能告诉我它在 Cortex-A7 上花几个周期，所以下文不谈快慢。

用 Nix 可以得到同一个版本的工具：

```bash
rev=23bf3288d87fd6d46b0f2ef6e7050b770839f5d6
nix shell \
  "github:NixOS/nixpkgs/${rev}#pkgsCross.armv7l-hf-multiplatform.stdenv.cc" \
  "github:NixOS/nixpkgs/${rev}#qemu"
```

编译和反汇编的命令很长，我在这个 shell 里定义了两个函数，后面都用它们：

```bash
acc() {
  armv7l-unknown-linux-gnueabihf-gcc -O2 -Wall -Wextra \
    -marm -march=armv7ve+simd -mtune=cortex-a7 -fomit-frame-pointer "$@"
}
dis() { armv7l-unknown-linux-gnueabihf-objdump -d "$@"; }
```

三个参数会影响你看到的指令：

- `-marm`：生成 32 位定长的 ARM 指令。ARMv7-A 还有一套 16 位和 32 位混排的 Thumb-2 编码，最后一节再看。
- `-march=armv7ve+simd`：Cortex-A7 支持的指令集，比基本的 `armv7-a` 多了硬件除法。
- `-fomit-frame-pointer`：Nixpkgs 的 GCC 默认保留帧指针，每个函数会多出几条和本文无关的指令。

所有文件放在同一个目录里，完整内容都在正文中。汇编文件的伪指令和注释写法见 [GNU 汇编指南](/posts/gnu-assembly/)。

## 一个循环，把正数加起来

`sum.c`：

```c
int sum_positive(const int *a, int n)
{
	int sum = 0;

	for (int i = 0; i < n; i++)
		if (a[i] > 0)
			sum += a[i];
	return sum;
}
```

```text nocollapse
$ acc -c sum.c
$ dis sum.o

sum.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <sum_positive>:
   0:	e3510000 	cmp	r1, #0
   4:	da000008 	ble	2c <sum_positive+0x2c>
   8:	e1a03000 	mov	r3, r0
   c:	e3a00000 	mov	r0, #0
  10:	e0831101 	add	r1, r3, r1, lsl #2
  14:	e4932004 	ldr	r2, [r3], #4
  18:	e3520000 	cmp	r2, #0
  1c:	c0800002 	addgt	r0, r0, r2
  20:	e1530001 	cmp	r3, r1
  24:	1afffffa 	bne	14 <sum_positive+0x14>
  28:	e12fff1e 	bx	lr
  2c:	e3a00000 	mov	r0, #0
  30:	e12fff1e 	bx	lr
```

每行依次是地址、机器码、指令。ARM 汇编的目的寄存器写在最左边，`str` 这类写内存的指令相反，源寄存器在左边。函数的两个参数 `a` 和 `n` 分别在 `r0` 和 `r1` 里，返回值也放在 `r0`。

|指令|执行之后改了什么|
|:---|:---|
|`cmp r1, #0`|只改标志位|
|`ble 2c`|上次比较的结果是小于等于时，PC 变成 `0x2c`|
|`add r1, r3, r1, lsl #2`|`r1 = r3 + r1 * 4`，也就是数组末尾的地址|
|`ldr r2, [r3], #4`|先 `r2 = *r3`，再 `r3 += 4`|
|`addgt r0, r0, r2`|上次比较的结果是大于时 `r0 += r2`，否则什么都不改|
|`bne 14`|上次比较的结果是不相等时，PC 变成 `0x14`|
|`bx lr`|PC 变成 `lr` 里的返回地址|

表里只有 `ldr` 碰了内存。ARM 是 Load/Store 架构：算术指令只读写寄存器，内存里的变量要先用 `ldr` 搬进来，算完再用 `str` 搬回去。

## 32 位里装了什么

每条 ARM 指令都是 4 字节。`add` 和 `addgt` 只差一个后缀，把它们汇编出来就能看到后缀放在哪里。`imm.s`：

```asm
	.syntax unified
	add	r0, r0, r2
	addgt	r0, r0, r2
	mov	r0, #0xff0
	mov	r0, #0x1234
	mvn	r0, #0
	ldr	r0, =0x12345678
```

```text nocollapse
$ acc -c imm.s
$ dis imm.o

imm.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <.text>:
   0:	e0800002 	add	r0, r0, r2
   4:	c0800002 	addgt	r0, r0, r2
   8:	e3a00eff 	mov	r0, #4080	@ 0xff0
   c:	e3010234 	movw	r0, #4660	@ 0x1234
  10:	e3e00000 	mvn	r0, #0
  14:	e51f0004 	ldr	r0, [pc, #-4]	@ 18 <.text+0x18>
  18:	12345678 	.word	0x12345678
```

前两条的机器码是 `e0800002` 和 `c0800002`，只有最高的 4 位不同。把第一条拆开：

|位|值|含义|
|:---|:---|:---|
|31-28|`1110`|条件：总是执行|
|27-25|`000`|第二操作数是寄存器|
|24-21|`0100`|操作：`add`|
|20|`0`|不改标志位|
|19-16|`0000`|第一操作数：`r0`|
|15-12|`0000`|目的寄存器：`r0`|
|11-0|`000000000010`|第二操作数：`r2`|

最高 4 位是条件码，`1110` 表示总是执行，`1100` 就是 `gt`。大多数 ARM 指令都有这个字段，所以大多数指令都能加条件后缀。

### 立即数只有 12 位

第二操作数一共 12 位，放不下任意的 32 位常数。它拆成两部分：低 8 位是一个数，高 4 位乘以 2 是循环右移的位数。`mov r0, #0xff0` 的低 12 位是 `eff`，意思是把 `0xff` 循环右移 28 位，正好是 `0xff0`。

凑不出来的常数，汇编器会报错。`bad_imm.s`：

```asm
	mov	r0, #0x12345678
```

```text
$ acc -c bad_imm.s
bad_imm.s: Assembler messages:
bad_imm.s:1: Error: invalid constant (12345678) after fixup
```

有两种办法。一种是写 `ldr r0, =0x12345678`，汇编器把常数放在代码后面，再生成一条 `ldr` 去读它，上面输出的最后两行就是。另一种是分两次写，GCC 这次选的是后者。`const.c`：

```c
int magic(void)
{
	return 0x12345678;
}
```

```text
$ acc -c const.c
$ dis const.o

const.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <magic>:
   0:	e3050678 	movw	r0, #22136	@ 0x5678
   4:	e3410234 	movt	r0, #4660	@ 0x1234
   8:	e12fff1e 	bx	lr
```

`movw` 写低 16 位，同时把高 16 位清零；`movt` 只写高 16 位，不动低 16 位。

### 读 PC 得到当前地址加 8

上面 `imm.o` 里那条 `ldr r0, [pc, #-4]` 在地址 `0x14`，要读的常数在 `0x18`，偏移却是 -4。这是因为 `pc` 读出来不是 `0x14`。`pc.c`：

```c
#include <stdio.h>

int main(void)
{
	unsigned int here;
	unsigned int pc;

	asm volatile(".balign	4\n"
		     "1:	mov	%0, pc\n\t"
		     "adr	%1, 1b"
		     : "=r"(pc), "=r"(here));
	printf("pc - address of the instruction = %u\n", pc - here);
	return 0;
}
```

```text
$ acc pc.c -o pc
$ qemu-arm -cpu cortex-a7 ./pc
pc - address of the instruction = 8
```

`0x14 + 8 - 4` 就是 `0x18`。这个 8 据我所知来自早期 ARM 的三级流水线：一条指令执行时，取指已经走到后面第二条。现在的流水线早就不是三级了，但手册把加 8 写进了架构，所有处理器都得照办。

objdump 会在注释里算好目标地址，平时不用自己加。

## 标志位：cmp 写，条件后缀读

`cmp a, b` 计算 `a - b`，丢掉差，只把差的特征记到状态寄存器 CPSR 的最高 4 位：

- N：差的最高位是 1，按有符号数看是负数。
- Z：差是 0。
- C：减法没有借位，也就是按无符号数看 `a >= b`。
- V：有符号溢出，这时 N 是反的。

`mrs` 能把 CPSR 读到普通寄存器里，我用它打印几组比较的结果。`flags.c`：

```c
#include <stdio.h>

static void show_cmp(unsigned int a, unsigned int b)
{
	unsigned int cpsr;

	asm volatile("cmp	%1, %2\n\t"
		     "mrs	%0, cpsr"
		     : "=r"(cpsr)
		     : "r"(a), "r"(b)
		     : "cc");
	printf("cmp %#10x, %#10x -> N=%u Z=%u C=%u V=%u\n", a, b, cpsr >> 31,
	       cpsr >> 30 & 1, cpsr >> 29 & 1, cpsr >> 28 & 1);
}

int main(void)
{
	show_cmp(5, 5);
	show_cmp(7, 5);
	show_cmp(5, 7);
	show_cmp(0xffffffff, 1);
	show_cmp(0x80000000, 1);
	return 0;
}
```

```text
$ acc flags.c -o flags
$ qemu-arm -cpu cortex-a7 ./flags
cmp        0x5,        0x5 -> N=0 Z=1 C=1 V=0
cmp        0x7,        0x5 -> N=0 Z=0 C=1 V=0
cmp        0x5,        0x7 -> N=1 Z=0 C=0 V=0
cmp 0xffffffff,        0x1 -> N=1 Z=0 C=1 V=0
cmp 0x80000000,        0x1 -> N=0 Z=0 C=1 V=1
```

第四行比较 `0xffffffff` 和 1。按无符号数看，前者大得多，C 是 1；按有符号数看，前者是 -1，小于 1，所以 N 是 1。`cmp` 不知道你要哪一种，它把两种答案都记下来，由后面的条件后缀来选：

|后缀|含义|条件|
|:---|:---|:---|
|`eq` / `ne`|相等 / 不相等|Z = 1 / Z = 0|
|`gt` / `le`|有符号大于 / 小于等于|Z = 0 且 N = V / 其余情况|
|`ge` / `lt`|有符号大于等于 / 小于|N = V / N ≠ V|
|`hi` / `ls`|无符号大于 / 小于等于|C = 1 且 Z = 0 / 其余情况|
|`hs` / `lo`|无符号大于等于 / 小于（也写作 `cs` / `cc`）|C = 1 / C = 0|
|`mi` / `pl`|负 / 非负|N = 1 / N = 0|

第五行说明为什么 `lt` 要看 N 和 V 两个标志：`0x80000000` 是最小的负数，减 1 之后溢出成了正数，N 是 0，全靠 V 是 1 才能判断出它小于 1。

反汇编里看到 `bhi` 或 `blo`，就知道 C 代码比较的是无符号数或指针；看到 `bgt` 或 `blt`，比较的是有符号数。

普通的算术指令不改标志位，除非加上 `s` 后缀，例如 `adds`。所以 `cmp` 的结果可以隔几条指令再用。

## 运算：第二个操作数可以顺路移位

`ops.c` 里有四个函数，每个只有一两条指令要看：

```c
int load(const int *a, int i)
{
	return a[i];
}

long long add64(long long a, long long b)
{
	return a + b;
}

int div2(int x)
{
	return x / 2;
}

int shr1(int x)
{
	return x >> 1;
}
```

```text nocollapse
$ acc -c ops.c
$ dis ops.o

ops.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <load>:
   0:	e7900101 	ldr	r0, [r0, r1, lsl #2]
   4:	e12fff1e 	bx	lr

00000008 <add64>:
   8:	e0900002 	adds	r0, r0, r2
   c:	e0a11003 	adc	r1, r1, r3
  10:	e12fff1e 	bx	lr

00000014 <div2>:
  14:	e0800fa0 	add	r0, r0, r0, lsr #31
  18:	e1a000c0 	asr	r0, r0, #1
  1c:	e12fff1e 	bx	lr

00000020 <shr1>:
  20:	e1a000c0 	asr	r0, r0, #1
  24:	e12fff1e 	bx	lr
```

`load` 把下标乘以 4、加上基址、读内存三件事写进了一条 `ldr`。ARM 的第二操作数在参与运算之前可以先移位，`lsl #2` 就是左移 2 位。

`add64` 把 64 位加法拆成两半。`adds` 加低 32 位，进位留在 C 里；`adc` 加高 32 位，再加上 C。64 位减法同理，用 `subs` 和 `sbc`。

`div2` 比 `shr1` 多一条 `add r0, r0, r0, lsr #31`，它给负数先加 1。为什么要加，运行一下就清楚。`ops_main.c`：

```c
#include <stdio.h>

int div2(int x);
int shr1(int x);

int main(void)
{
	unsigned int q;

	printf("-7 / 2 = %d\n", div2(-7));
	printf("-7 >> 1 = %d\n", shr1(-7));
	asm volatile("udiv	%0, %1, %2" : "=r"(q) : "r"(7), "r"(0));
	printf("udiv 7, 0 = %u\n", q);
	return 0;
}
```

```text
$ acc ops_main.c ops.o -o ops
$ qemu-arm -cpu cortex-a7 ./ops
-7 / 2 = -3
-7 >> 1 = -4
udiv 7, 0 = 0
```

算术右移 `asr` 向负无穷取整，C 的除法向零取整，奇数的负数会差 1。

最后一行是另一个坑：除以 0 不会触发异常，结果就是 0。手册对 ARMv7-A 的 `udiv` 和 `sdiv` 就是这样规定的。在 C 里整数除以 0 是未定义行为，不要依赖这个 0。

其余的运算指令按名字就能猜到，下表供查：

|指令|结果|备注|
|:---|:---|:---|
|`add` / `sub`|`Rn + Op2` / `Rn - Op2`||
|`rsb`|`Op2 - Rn`|`rsb r0, r1, #0` 就是取负|
|`adc` / `sbc`|`Rn + Op2 + C` / `Rn - Op2 - !C`|多字长加减|
|`mul` / `mla`|`Rn * Rm` / `Rn * Rm + Ra`|只留低 32 位|
|`udiv` / `sdiv`|无符号 / 有符号除法||
|`and` / `orr` / `eor`|按位与 / 或 / 异或|取出、置位、翻转某几位|
|`bic`|`Rn & ~Op2`|清除某几位|
|`mov` / `mvn`|`Op2` / `~Op2`|`mvn r0, #0` 得到全 1|
|`cmp` / `cmn`|只按 `Rn - Op2` / `Rn + Op2` 改标志位||
|`tst` / `teq`|只按 `Rn & Op2` / `Rn ^ Op2` 改标志位|`tst r0, #8` 之后的 `ne` 表示第 3 位是 1|
|`lsl` / `lsr` / `asr`|左移 / 逻辑右移 / 算术右移|`lsr` 高位补 0，`asr` 补符号位|
|`ror` / `rrx`|循环右移 / 带上 C 循环右移 1 位||

## 访存：写在方括号外的偏移最后才加

访存指令要回答三个问题：读写几个字节，地址怎么算，基址寄存器变不变。`mem.c` 把它们各试了一遍：

```c
#include <stdio.h>

int load_char(const char *p)
{
	return *p;
}

int load_schar(const signed char *p)
{
	return *p;
}

int main(void)
{
	static const char byte = 0xff;
	int a[] = { 10, 20, 30 };
	int b[4] = { 0 };
	int *p;
	int v;

	printf("char 0xff:        %d\n", load_char(&byte));
	printf("signed char 0xff: %d\n",
	       load_schar((const signed char *)&byte));

	p = a;
	asm volatile("ldr	%0, [%1, #4]" : "=r"(v), "+r"(p) : : "memory");
	printf("ldr v, [p, #4]:   v = %d, p = a + %td\n", v, p - a);
	p = a;
	asm volatile("ldr	%0, [%1, #4]!" : "=r"(v), "+r"(p) : : "memory");
	printf("ldr v, [p, #4]!:  v = %d, p = a + %td\n", v, p - a);
	p = a;
	asm volatile("ldr	%0, [%1], #4" : "=r"(v), "+r"(p) : : "memory");
	printf("ldr v, [p], #4:   v = %d, p = a + %td\n", v, p - a);

	p = b + 4;
	asm volatile("ldm	%1, {r4-r6}\n\t"
		     "stmdb	%0!, {r4-r6}"
		     : "+r"(p)
		     : "r"(a)
		     : "r4", "r5", "r6", "memory");
	printf("stmdb p!:         b = { %d, %d, %d, %d }, p = b + %td\n", b[0],
	       b[1], b[2], b[3], p - b);
	return 0;
}
```

```text
$ acc mem.c -o mem
$ qemu-arm -cpu cortex-a7 ./mem
char 0xff:        255
signed char 0xff: -1
ldr v, [p, #4]:   v = 20, p = a + 0
ldr v, [p, #4]!:  v = 20, p = a + 1
ldr v, [p], #4:   v = 10, p = a + 1
stmdb p!:         b = { 0, 10, 20, 30 }, p = b + 1
```

### char 是无符号的

第一行打印 255，同样的代码在 x86 上得到 -1。看反汇编：

```text nocollapse
$ acc -c mem.c
$ dis mem.o --disassemble=load_char

mem.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <load_char>:
   0:	e5d00000 	ldrb	r0, [r0]
   4:	e12fff1e 	bx	lr

Disassembly of section .text.startup:
$ dis mem.o --disassemble=load_schar

mem.o:     file format elf32-littlearm


Disassembly of section .text:

00000008 <load_schar>:
   8:	e1d000d0 	ldrsb	r0, [r0]
   c:	e12fff1e 	bx	lr

Disassembly of section .text.startup:
```

`ldrb` 读 1 字节，高位补 0；`ldrsb` 读 1 字节，高位补符号位。C 标准让平台决定 `char` 有没有符号，ARM 的调用标准 AAPCS32 选了无符号。所以把 `char` 当成小整数存负数的代码，从 x86 搬到这里就会出错。

其他宽度也是这套命名：`h` 是 2 字节，`d` 是 8 字节，不写就是 4 字节。`b` 和 `h` 前面加 `s` 表示读入时补符号位。写内存没有补位的问题，只有 `strb`、`strh`、`str` 和 `strd`。

### 三种寻址方式

|写法|访问的地址|之后的 `r1`|相当于|
|:---|:---|:---|:---|
|`ldr r0, [r1, #4]`|`r1 + 4`|不变|`p[1]`|
|`ldr r0, [r1, #4]!`|`r1 + 4`|`r1 + 4`|`*++p`|
|`ldr r0, [r1], #4`|`r1`|`r1 + 4`|`*p++`|

方括号里是这次访问的地址，感叹号表示把它写回基址寄存器。偏移写在方括号外，就先访问，再加。开头那个循环用的是第三种。

### push 和 pop 是一次搬多个寄存器

`ldm` 和 `stm` 用一条指令读写一组寄存器，编号最小的寄存器总是在最低的地址。后缀说明地址怎么走：`ia` 是用完再加，`db` 是先减再用。

程序输出的最后一行，`stmdb p!, {r4-r6}` 从 `b + 4` 往下写了三个数，`p` 停在最后写的位置。把 `p` 换成 `sp`，这就是压栈：

- `push {r4, lr}` 等于 `stmdb sp!, {r4, lr}`
- `pop {r4, pc}` 等于 `ldmia sp!, {r4, pc}`

老代码里还有 `stmfd` 和 `ldmfd`，它们分别是 `stmdb` 和 `ldmia` 的别名。

## 函数调用：r4 到 r11 要原样还回去

调用者和被调用者共用一套寄存器，所以要约定谁可以改哪些。这个约定就是 AAPCS32，不同编译器生成的代码靠它才能互相调用。`call.c`：

```c
int g(int x);

int f(int a, int b)
{
	return g(a) + b;
}

int twice(int a, int b)
{
	return g(a) + g(b);
}
```

```text nocollapse
$ acc -c call.c
$ dis -r call.o

call.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <f>:
   0:	e52de004 	push	{lr}		@ (str lr, [sp, #-4]!)
   4:	e24dd00c 	sub	sp, sp, #12
   8:	e58d1004 	str	r1, [sp, #4]
   c:	ebfffffe 	bl	0 <g>
			c: R_ARM_CALL	g
  10:	e59d1004 	ldr	r1, [sp, #4]
  14:	e0800001 	add	r0, r0, r1
  18:	e28dd00c 	add	sp, sp, #12
  1c:	e49df004 	pop	{pc}		@ (ldr pc, [sp], #4)

00000020 <twice>:
  20:	e92d4010 	push	{r4, lr}
  24:	e24dd008 	sub	sp, sp, #8
  28:	e58d1004 	str	r1, [sp, #4]
  2c:	ebfffffe 	bl	0 <g>
			2c: R_ARM_CALL	g
  30:	e1a04000 	mov	r4, r0
  34:	e59d0004 	ldr	r0, [sp, #4]
  38:	ebfffffe 	bl	0 <g>
			38: R_ARM_CALL	g
  3c:	e0840000 	add	r0, r4, r0
  40:	e28dd008 	add	sp, sp, #8
  44:	e8bd8010 	pop	{r4, pc}
```

`g` 在别的文件里，链接之前 `bl` 的目标还是空的，`R_ARM_CALL` 是留给链接器的记录。

`f` 在调用 `g` 之后还要用 `b`，而 `b` 在 `r1` 里，`g` 有权改掉它，所以 `f` 先把它存到栈上。`twice` 要保住第一次调用的返回值，它选了 `r4`，因为 `g` 保证不改 `r4`。代价是 `twice` 自己也得遵守这个保证，于是开头 `push {r4, lr}`，结尾 `pop {r4, pc}`。最后这条同时做了三件事：恢复 `r4`，释放栈，把当初的 `lr` 装进 `pc` 完成返回。

|寄存器|用途|调用之后|
|:---|:---|:---|
|`r0`-`r3`|前四个参数，返回值在 `r0`（64 位时是 `r0` 和 `r1`）|可能变了|
|`r4`-`r11`|局部变量|不变|
|`r12`（`ip`）|临时寄存器，链接器插入的代码也可以用|可能变了|
|`r13`（`sp`）|栈顶|不变|
|`r14`（`lr`）|`bl` 把返回地址写在这里|变了|
|`r15`（`pc`）|见上文||

`r9` 由平台规定，Linux 上按普通的局部变量处理。放不下的参数走栈。

`f` 只存了 `lr` 和 `b` 共 8 字节，却一共用掉了 16 字节。标准只要求函数调用处的 `sp` 是 8 的倍数，多出来的 8 字节是 GCC 自己留的，我没有查出原因。

## 跳转就是改 PC

|指令|执行之后|对应的 C 代码|
|:---|:---|:---|
|`b label`|`pc = label`|`goto`、循环|
|`bl func`|`lr` = 下一条指令的地址，`pc = func`|`func()`|
|`bx lr`|`pc = lr`|`return`|
|`blx r3`|`lr` = 下一条指令的地址，`pc = r3`|通过函数指针调用|
|`pop {..., pc}`、`ldr pc, [...]`|`pc` = 内存里的值|返回、跳转表|

`bx` 和 `blx` 还会看目标地址的最低位：1 表示目标是 Thumb 代码，0 表示 ARM 代码。ARMv7-A 里 `pop` 和 `ldr` 写 PC 时也遵守这条规则。

`b` 和 `bl` 把距离编码在指令的低 24 位里，单位是 4 字节，所以只能跳到前后 32 MB 以内。目标更远怎么办？我把一个函数放到 64 MB 之外。`far.s`：

```asm
	.syntax unified
	.arm
	.global	_start
	.type	_start, %function
_start:
	bl	far_func
	b	.

	.section .far, "ax", %progbits
	.type	far_func, %function
far_func:
	bx	lr
```

```text
$ acc -c far.s
$ armv7l-unknown-linux-gnueabihf-ld -Ttext=0x10000 \
    --section-start=.far=0x4000000 far.o -o far
$ dis far

far:     file format elf32-littlearm


Disassembly of section .text:

00010000 <_start>:
   10000:	eb000000 	bl	10008 <__far_func_veneer>
   10004:	eafffffe 	b	10004 <_start+0x4>

00010008 <__far_func_veneer>:
   10008:	e51ff004 	ldr	pc, [pc, #-4]	@ 1000c <__far_func_veneer+0x4>
   1000c:	04000000 	.word	0x04000000

Disassembly of section .far:

04000000 <far_func>:
 4000000:	e12fff1e 	bx	lr
```

链接没有报错。链接器在附近插了一小段叫 `__far_func_veneer` 的代码，让 `bl` 先跳到它，它再把紧跟在后面的完整地址读进 `pc`。

我本来以为这段代码会借 `r12` 中转，结果它没有用到任何通用寄存器。不过 AAPCS32 允许它改 `r12`，所以手写汇编时，不要指望 `r12` 里的值能活过一条 `bl`。

## svc：硬件换了栈，但没有替你保存 r0

前面的程序都运行在 User 模式。应用程序请内核办事时执行 `svc`，处理器切到 Supervisor（SVC）模式，跳到内核设好的入口。要看清这一步，得自己当一回内核。

下面这个程序不依赖操作系统，直接在模拟的 i.MX6UL 板子上启动。`start.S` 设好异常向量表和两个栈，切到 User 模式，再提供 `svc` 的入口：

```asm
	.syntax unified
	.global	_start
_start:
	ldr	r0, =vectors
	mcr	p15, 0, r0, c12, c0, 0	@ 向量表地址写入 VBAR
	ldr	sp, =0x80200000		@ SVC 模式的 sp
	cps	#0x10			@ 切到 User 模式
	ldr	sp, =0x80300000		@ User 模式的 sp
	bl	user_main
	b	.

	.balign	32
vectors:
	b	.			@ 复位
	b	.			@ 未定义指令
	b	svc_entry		@ svc
	b	.			@ 取指异常
	b	.			@ 数据异常
	b	.			@ Hyp 陷入
	b	.			@ IRQ
	b	.			@ FIQ

svc_entry:
	push	{r0-r3, r12, lr}
	mrs	r0, cpsr
	mrs	r1, spsr
	mov	r2, lr
	mov	r3, sp
	bl	svc_handler
	ldm	sp!, {r0-r3, r12, pc}^	@ pc = lr，cpsr = spsr
```

`mode.c` 通过 UART1 打印寄存器。串口的寄存器就在内存地址空间里，用普通的 `str` 写进去即可：

```c
/* i.MX6UL 和 i.MX6ULL 的 UART1、WDOG1 寄存器 */
#define UART1_UTXD (*(volatile unsigned int *)0x02020040)
#define UART1_UCR1 (*(volatile unsigned int *)0x02020080)
#define UART1_UCR2 (*(volatile unsigned int *)0x02020084)
#define WDOG1_WCR (*(volatile unsigned short *)0x020bc000)

static void put_str(const char *s)
{
	while (*s)
		UART1_UTXD = *s++;
}

static void put_reg(const char *name, unsigned int v)
{
	put_str(name);
	for (int shift = 28; shift >= 0; shift -= 4)
		UART1_UTXD = "0123456789abcdef"[v >> shift & 0xf];
	put_str("\n");
}

static void put_state(const char *title)
{
	unsigned int cpsr;
	unsigned int sp;

	asm volatile("mrs	%0, cpsr" : "=r"(cpsr));
	asm volatile("mov	%0, sp" : "=r"(sp));
	put_str(title);
	put_reg("  cpsr = ", cpsr);
	put_reg("  sp   = ", sp);
}

void svc_handler(unsigned int cpsr, unsigned int spsr, unsigned int lr,
		 unsigned int sp)
{
	unsigned int midr;

	asm volatile("mrc	p15, 0, %0, c0, c0, 0" : "=r"(midr));
	put_str("in svc_handler\n");
	put_reg("  cpsr = ", cpsr);
	put_reg("  sp   = ", sp);
	put_reg("  spsr = ", spsr);
	put_reg("  lr   = ", lr);
	put_reg("  midr = ", midr);
}

void user_main(void)
{
	unsigned int next;

	UART1_UCR1 = 1; /* 使能 UART */
	UART1_UCR2 = 1 << 2 | 1; /* 使能发送，不复位 */
	put_state("before svc\n");
	asm volatile("adr	%0, 1f\n\t"
		     "svc	#0\n"
		     "1:"
		     : "=r"(next)
		     :
		     : "memory");
	put_state("after svc\n");
	put_reg("  next = ", next);
	WDOG1_WCR = 0; /* 软件复位，QEMU 因 -no-reboot 退出 */
}
```

```text nocollapse
$ acc -ffreestanding -nostdlib -static \
    -Wl,-Ttext=0x80010000,-z,noexecstack start.S mode.c -o mode.elf
$ qemu-system-arm -M mcimx6ul-evk -nographic -no-reboot -kernel mode.elf
before svc
  cpsr = 400001d0
  sp   = 802ffff8
in svc_handler
  cpsr = 600001d3
  sp   = 801fffe8
  spsr = 600001d0
  lr   = 800103b8
  midr = 410fc075
after svc
  cpsr = 600001d0
  sp   = 802ffff8
  next = 800103b8
```

逐项对照：

- `cpsr` 的低 5 位是当前模式，`10000` 是 User，`10011` 是 SVC。
- `sp` 换成了另一个寄存器。SVC 模式有自己的 `sp`，我在 `_start` 里把它设成 `0x80200000`，减去入口处压的 6 个寄存器，就是打印出的值。
- `spsr` 是 `svc` 之前的 `cpsr`，`lr` 等于 `next`，也就是 `svc` 下一条指令的地址。SVC 模式的 `lr` 也是独立的，User 模式的 `lr` 没有被覆盖。

两次 User 模式的 `cpsr` 最高位不同，那是打印函数里的比较指令改了标志位。

硬件只做了这些：保存返回地址和 `cpsr`，切换模式，屏蔽 IRQ，跳到向量表。`r0` 到 `r12` 在两种模式下是同一组，硬件没有保存它们。所以 `svc_entry` 要自己压 `r0`-`r3`、`r12` 和 `lr`，因为接下来的 C 函数有权改它们。最后的 `ldm sp!, {..., pc}^` 带一个 `^`，表示写 `pc` 的同时把 `spsr` 还给 `cpsr`，一条指令同时回到原来的位置和原来的模式。

> [!WARNING] 别和 Cortex-M 混淆
> Cortex-M（例如 STM32）进入中断时，硬件会自动把 `r0`-`r3`、`r12` 等寄存器压栈，中断函数可以写成普通的 C 函数。Cortex-A7 没有这个机制。

中断（IRQ）走的也是这条路，只有两点不同：它有自己的 IRQ 模式和对应的 `sp`、`lr`、`spsr`；`lr` 里的地址比该返回的地址多 4，入口处要先减掉。FIQ 模式还多备了一份 `r8`-`r12`，可以少压几个寄存器。

这个程序里还有三条只在系统代码中出现的指令：

- `mrs` 和 `msr`：在 `cpsr`、`spsr` 和普通寄存器之间搬数据。
- `cps`：切换模式。它的变体 `cpsid i` 和 `cpsie i` 用来关、开 IRQ。
- `mrc` 和 `mcr`：读、写系统控制寄存器，MMU、Cache 和向量表地址都在那里设置。名字的最后一个字母是数据来源，`mcr` 从普通寄存器（r）写到协处理器（c）。

`midr` 就是用 `mrc` 读的处理器型号，中间的 `c07` 表示 Cortex-A7。

在 Linux 上，32 位 ARM 程序把系统调用号放在 `r7`，参数从 `r0` 开始放，然后执行 `svc #0`。

## ldrex 和 strex：四个线程同时加一

`counter++` 至少要三条指令：读、加、写。i.MX6ULL 只有一个核，但线程随时可能在三条指令中间被切走，另一个线程加的值就会被覆盖。我开 4 个线程，各加 100 万次，用两种写法对比。`counter.c`：

```c
#include <pthread.h>
#include <stdio.h>

#define THREADS 4
#define ROUNDS 1000000

static int plain;
static int exclusive;

static void add_plain(int *p)
{
	int v;

	asm volatile("ldr	%0, [%1]\n\t"
		     "add	%0, %0, #1\n\t"
		     "str	%0, [%1]"
		     : "=&r"(v)
		     : "r"(p)
		     : "memory");
}

static int add_exclusive(int *p)
{
	int retries = 0;
	int v;
	int failed;

	asm volatile("1:	ldrex	%0, [%3]\n\t"
		     "add	%0, %0, #1\n\t"
		     "strex	%1, %0, [%3]\n\t"
		     "cmp	%1, #0\n\t"
		     "addne	%2, %2, #1\n\t"
		     "bne	1b"
		     : "=&r"(v), "=&r"(failed), "+r"(retries)
		     : "r"(p)
		     : "cc", "memory");
	return retries;
}

static void *worker(void *arg)
{
	int *retries = arg;

	for (int i = 0; i < ROUNDS; i++) {
		add_plain(&plain);
		*retries += add_exclusive(&exclusive);
	}
	return NULL;
}

int main(void)
{
	pthread_t threads[THREADS];
	int retries[THREADS] = { 0 };
	int total = 0;

	for (int i = 0; i < THREADS; i++)
		pthread_create(&threads[i], NULL, worker, &retries[i]);
	for (int i = 0; i < THREADS; i++) {
		pthread_join(threads[i], NULL);
		total += retries[i];
	}
	printf("expected:    %d\n", THREADS * ROUNDS);
	printf("ldr/str:     %d\n", plain);
	printf("ldrex/strex: %d (strex failed %d times)\n", exclusive, total);
	return 0;
}
```

```text
$ acc counter.c -o counter
$ qemu-arm -cpu cortex-a7 ./counter
expected:    4000000
ldr/str:     3659442
ldrex/strex: 4000000 (strex failed 6806730 times)
```

普通写法丢的次数每次都不同，我跑了十遍，在 19.4 万到 34.3 万次之间。`ldrex` 和 `strex` 十遍都没丢。

`ldrex` 读内存，同时给这个地址做一个标记。`strex` 只在标记还在时才写入：别的核写过这个地址，或者标记被清掉了，它就不写。写成功时结果寄存器是 0，失败是 1，失败就从 `ldrex` 重来。好比改一份共享文档：提交时发现别人已经改过，就拉下最新版重做一遍。

失败的次数是 QEMU 模拟出来的，和真芯片没有关系。

写这种循环要注意两点：

- `ldrex` 和 `strex` 之间不要再放别的读写。Cortex-A7 的手册说，被标记的那一行如果被挤出缓存，标记就会清除。
- 切换线程时，内核要用 `clrex` 清掉标记，免得新线程的 `strex` 用上旧线程的标记。

平时用不着手写。C11 的原子操作会生成同样的循环，互斥锁也建立在它上面。`atomic.c`：

```c
#include <stdatomic.h>

int inc_relaxed(atomic_int *p)
{
	return atomic_fetch_add_explicit(p, 1, memory_order_relaxed);
}

void publish(int *data, atomic_int *ready)
{
	*data = 42;
	atomic_store_explicit(ready, 1, memory_order_release);
}
```

```text nocollapse
$ acc -c atomic.c
$ dis atomic.o

atomic.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <inc_relaxed>:
   0:	e1a03000 	mov	r3, r0
   4:	e1930f9f 	ldrex	r0, [r3]
   8:	e2802001 	add	r2, r0, #1
   c:	e1831f92 	strex	r1, r2, [r3]
  10:	e3510000 	cmp	r1, #0
  14:	012fff1e 	bxeq	lr
  18:	eafffff9 	b	4 <inc_relaxed+0x4>

0000001c <publish>:
  1c:	e3a0302a 	mov	r3, #42	@ 0x2a
  20:	e5803000 	str	r3, [r0]
  24:	e3a03001 	mov	r3, #1
  28:	f57ff05b 	dmb	ish
  2c:	e5813000 	str	r3, [r1]
  30:	e12fff1e 	bx	lr
```

### dmb 管的是顺序

`inc_relaxed` 就是刚才的循环。`publish` 解决的是另一个问题：先写数据，再写标志，另一个核看到标志时，数据必须已经到位。ARMv7-A 允许其他核以不同的顺序看到这两次写入，中间的 `dmb ish` 就是用来禁止这件事的。i.MX6ULL 是单核，线程之间不会遇到这个问题，但 DMA 控制器也会从内存里读数据，驱动程序照样需要屏障。

三条屏障指令各管一件事：

- `dmb`：保证其他观察者先看到它前面的读写，再看到后面的。它不管别的指令。
- `dsb`：包含 `dmb` 的保证，而且等前面的读写真正完成，才执行后面的任何指令。修改页表之后要用它。
- `isb`：清空流水线，后面的指令重新取。改了系统控制寄存器之后要用它。

这一段我只能给出编译结果。我的主机是 x86，内存顺序比 ARM 严格，不适合用来复现少了 `dmb` 的错误，所以我没有试。

## 换成 Thumb-2，同一个函数只要 32 字节

很多发行版的 32 位 ARM 编译器默认生成 Thumb-2 代码，你手里的反汇编更可能是这样：

```text nocollapse
$ acc -mthumb -c sum.c -o sum_thumb.o
$ dis sum_thumb.o

sum_thumb.o:     file format elf32-littlearm


Disassembly of section .text:

00000000 <sum_positive>:
   0:	2900      	cmp	r1, #0
   2:	dd0b      	ble.n	1c <sum_positive+0x1c>
   4:	4603      	mov	r3, r0
   6:	2000      	movs	r0, #0
   8:	eb03 0181 	add.w	r1, r3, r1, lsl #2
   c:	f853 2b04 	ldr.w	r2, [r3], #4
  10:	2a00      	cmp	r2, #0
  12:	bfc8      	it	gt
  14:	1880      	addgt	r0, r0, r2
  16:	428b      	cmp	r3, r1
  18:	d1f8      	bne.n	c <sum_positive+0xc>
  1a:	4770      	bx	lr
  1c:	2000      	movs	r0, #0
  1e:	4770      	bx	lr
$ armv7l-unknown-linux-gnueabihf-size sum.o sum_thumb.o
   text	   data	    bss	    dec	    hex	filename
     52	      0	      0	     52	     34	sum.o
     32	      0	      0	     32	     20	sum_thumb.o
```

逻辑和开头一模一样，体积少了 38%。读的时候要改两个习惯：

- 指令有 2 字节的，也有 4 字节的（带 `.w`）。2 字节放不下条件码，所以 `addgt` 前面多了一条 `it gt`，由它给后面的指令加上条件。
- 读 `pc` 得到的是当前地址加 4。把 `pc.c` 用 Thumb 编译一遍就能看到：

```text
$ acc -mthumb pc.c -o pc_thumb
$ qemu-arm -cpu cortex-a7 ./pc_thumb
pc - address of the instruction = 4
```

有一个问题 QEMU 回答不了：`addgt` 省掉了一次跳转，但不管条件成不成立都要占一个位置，它真的比 `ble` 跳过去快吗？我猜答案取决于数组里正负数的排列有多难预测。下一步我想在真的 i.MX6ULL 上用性能计数器量一下。

## 参考资料

- [ARM Architecture Reference Manual, ARMv7-A and ARMv7-R edition（DDI 0406C.d）](https://developer.arm.com/documentation/ddi0406/cd)：条件码、立即数编码、读 PC、异常入口、屏障和除以 0 的规定。
- [Cortex-A7 MPCore Technical Reference Manual（DDI 0464）](https://developer.arm.com/documentation/ddi0464/f)：硬件除法、`midr` 和独占监视器的实现。
- [AAPCS32（2024Q3）](https://github.com/ARM-software/abi-aa/blob/2024Q3/aapcs32/aapcs32.rst)：寄存器分工、栈对齐、`char` 的符号和 `r12` 的用途。
- [QEMU: mcimx6ul-evk](https://www.qemu.org/docs/master/system/arm/mcimx6ul-evk.html)：本文用到的开发板模拟了哪些外设。
- [syscall(2)](https://man7.org/linux/man-pages/man2/syscall.2.html)：各架构的系统调用约定，本文用到 `arm/EABI` 一行。
