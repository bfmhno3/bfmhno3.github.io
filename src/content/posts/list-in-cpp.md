---
title: "C++ 中的 list"
commentId: "post:list-in-cpp"
published: "2026-01-03 21:05:00 +08:00"
updated: 2026-12-23
description: "我用 GCC 16.2.0 写了一套微基准，让 std::list 和 std::vector 做了十项对比，list 只赢了三项。这篇解释它为什么输，以及哪些场景仍然值得用它。"
category: Note
tags:
  - C++
draft: false
comment: true
---

同样是把 1000 万个 `int` 加一遍，`std::vector` 用了 2.56 ms，`std::list` 用了 23.89 ms。我把 `list` 的同一批节点打乱顺序再加一遍，变成了 1609.20 ms。那 `list` 还有什么理由留着？

我写了一套微基准，让两个容器做了十项对比。`list` 只赢了三项，但其中一项是 $O(1)$ 对 $O(N)$，`vector` 追不上。

## 环境

- CPU：AMD Ryzen 7 PRO 6850U（Zen 3+，16 MB L3）
- 系统：NixOS，Linux 6.18.70，glibc 2.44
- 编译器：GCC 16.2.0，参数 `-O2 -std=c++20 -Wall -Wextra`
- 计时：`std::chrono::steady_clock` 的墙钟时间
- 内存：`/proc/self/statm` 里常驻集的增量

编译器来自 nixpkgs-unstable，用 Nix 可以得到同一个版本：

```bash
nix shell github:NixOS/nixpkgs/23bf3288d87fd6d46b0f2ef6e7050b770839f5d6#gcc16
```

Nixpkgs 的 `g++` 会默认附加一些加固参数（例如 `-fstack-protector-strong`），换成其他发行版的 GCC，数字会有出入。

完整代码在[这个 Gist](https://gist.github.com/bfmhno3/ecbbdd80c9ab126cbde9680c249f3bae/b8ebc5023cb721ce1fb182b47772dab23ccb0add)，链接固定在本文使用的版本。下载、编译、运行：

```text
$ curl -fsSLO https://gist.githubusercontent.com/bfmhno3/ecbbdd80c9ab126cbde9680c249f3bae/raw/b8ebc5023cb721ce1fb182b47772dab23ccb0add/list_vs_vector_benchmark.cc
$ g++ -O2 -std=c++20 -Wall -Wextra list_vs_vector_benchmark.cc -o bench
$ ./bench
=== resident memory for 10000000 ints ===
vector: +39064 KiB
list:   +312500 KiB

=== sum 10000000 ints (best of 5) ===
vector:                 2.56 ms
list, nodes in order:   23.89 ms
list, nodes shuffled:   1609.20 ms

=== sort 1000000 random ints ===
vector std::sort: 44.29 ms
list   l.sort():  342.08 ms

=== insert 1000 at a known middle position, N = 200000 ===
vector: 4.76 ms
list:   0.01 ms

=== insert 2000 at random positions, N = 1000000 ===
vector: 58.36 ms
list:   2435.65 ms

=== insert 100000 at the front ===
vector insert(begin): 242.14 ms
list   push_front:    1.09 ms

=== move 1000000 ints into another container ===
vector insert(range):     476.34 us
list   splice(all):       0.75 us (b.size()=0)
list   splice(sub-range): 2398.03 us (b.size()=1)

=== erase every even element, N = 1000000 ===
vector erase-remove: 2.84 ms (size=499224)
list   remove_if:    10.88 ms (size=499224)

checksum: 4914483616785
```

耗时每次都会变。我一共跑了四遍，十项的胜负都没有变。抖动最大的是搬运那一组：区间 `splice` 在 2.3 到 3.2 ms 之间，`vector` 的区间插入在 0.46 到 0.71 ms 之间。整条链表的 `splice` 不到 1 µs，这么短的计时只适合看数量级。

## 十项对比，list 赢了三项

|对比|胜者|差距|
|:---|:---|:---|
|内存占用|`vector`|8.0 倍|
|遍历，节点按顺序排列|`vector`|9.3 倍|
|遍历，节点打乱|`vector`|629 倍|
|排序|`vector`|7.7 倍|
|删除所有偶数|`vector`|3.8 倍|
|插入，位置已知|**`list`**|数百倍（`list` 的耗时只剩一位有效数字）|
|插入，位置随机|`vector`|42 倍|
|头部插入|**`list`**|222 倍|
|搬走整条链表|**`list`**|$O(1)$ 对 $O(N)$|
|搬走链表的一段|`vector`|5.0 倍|

输掉的七项都和节点在内存里的样子有关，先从它讲起。

## 一个 int 占 32 字节：节点的内存布局

`std::list` 是双向链表，每个元素单独分配一个节点。libstdc++ 把首尾接成一个环，接头处放一个不存数据的哨兵，`end()` 指向的就是它：

```mermaid
graph LR
    S["哨兵<br/>end()"] <--> A["节点 1<br/>begin()"]
    A <--> B["节点 2"]
    B <--> C["节点 3"]
    C <--> S
```

图里每条双向边是一对指针：一个 `next`，一个 `prev`。

打个比方，`vector` 是一整排连续车位，找第 10 辆车直接走过去就行；`list` 的车停在全城各处，每辆车上贴着上一辆和下一辆的地址，只能从第 1 辆开始挨个找。所以 `list` 没有 `l[5]` 这种写法。

地址条也要占地方。在 64 位系统上，两个指针 16 字节，`int` 4 字节，对齐再补 4 字节，一个节点是 24 字节。glibc 的 `malloc` 给每块内存加 8 字节的头，再向上取整到 16 的倍数，最后每个 `int` 占 32 字节。输出里的 312500 KiB 除以 1000 万，正好是这个数。真正的数据只占八分之一。

构造函数和 `merge`、`unique`、`reverse` 等其余接口不影响选哪个容器，这里不展开，见 [cppreference](https://en.cppreference.com/w/cpp/container/list)。

## 遍历、排序、删除：都输在逐个节点往下走

两个容器用的是同一个循环：

```cpp
std::int64_t sum = 0;
for (const auto& value : container) {
  sum += value;
}
```

`vector` 的下一个地址不用读内存就能算出来，CPU 可以提前取数据，还能让几次加法重叠执行。`list` 的下一个地址写在当前节点里，不读完这个节点就不知道下一步去哪。一条 64 字节的 cache line 又只装得下 2 个节点，却装得下 16 个 `int`。

这还是 `list` 的最好情况：节点是一口气分配的，在内存里一个挨一个，硬件预取器帮得上忙。真实程序边插边删，链表顺序和地址顺序会慢慢脱节。我模拟了最坏的情况，节点全部留在原地，只把它们随机重新串一遍：

```cpp
// nodes 保存了每个节点的迭代器
std::shuffle(nodes.begin(), nodes.end(), rng);
for (const auto& node : nodes) {
  list.splice(list.end(), list, node);
}
```

这些节点一共约 300 MB，远大于 16 MB 的 L3，打乱之后几乎每一步都要等主存。同一批节点，同一个循环，只换了顺序就慢了几十倍，这是整套基准里我最没想到的结果。

排序和删除输在同一件事上。`l.sort()` 是归并排序，复杂度也是 $O(N \log N)$，但链表越排越乱，后面几轮合并很可能就是在做上面那种乱序遍历。`remove_if` 除了逐个走，还要把删掉的节点逐个释放；`vector` 的 [erase-remove](/posts/vector-in-cpp/#erase-remove为什么-remove-之后-size-还是-8) 只要顺着连续内存扫一遍，把留下的元素往前挪。

另外，`list` 只能用自己的 `l.sort()`。`std::sort` 要求随机访问迭代器，而 `list` 的迭代器只会 `++` 和 `--`。比如这个 `sort_list_fail.cc`：

```cpp
#include <algorithm>
#include <list>

int main() {
  std::list<int> l = {3, 1, 2};
  std::sort(l.begin(), l.end());
}
```

它在编译时就会失败（`/nix/store/...` 这些路径在你的机器上会不同）：

```text
$ g++ -std=c++20 sort_list_fail.cc
In file included from /nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/algorithm:63,
                 from sort_list_fail.cc:1:
/nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_algo.h: In instantiation of ‘constexpr void std::__sort(_RandomAccessIterator, _RandomAccessIterator, _Compare) [with _RandomAccessIterator = _List_iterator<int>; _Compare = less<void>]’:
/nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_algo.h:4817:18:   required from ‘constexpr void std::sort(_RAIter, _RAIter) [with _RAIter = _List_iterator<int>]’
 4817 |       std::__sort(__first, __last, __gnu_cxx::__ops::less());
      |       ~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
sort_list_fail.cc:6:12:   required from here
    6 |   std::sort(l.begin(), l.end());
      |   ~~~~~~~~~^~~~~~~~~~~~~~~~~~~~
/nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_algo.h:1914:50: error: no match for ‘operator-’ (operand types are ‘std::_List_iterator<int>’ and ‘std::_List_iterator<int>’)
 1914 |                                 std::__lg(__last - __first) * 2,
      |                                           ~~~~~~~^~~~~~~~~
  • there are 2 candidates
In file included from /nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_algobase.h:66,
                 from /nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/algorithm:62:
    • candidate 1: ‘template<class _IteratorL, class _IteratorR> constexpr decltype ((__y.base() - __x.base())) std::operator-(const reverse_iterator<_IteratorL>&, const reverse_iterator<_IteratorR>&)’
      /nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_iterator.h:620:5:
        620 |     operator-(const reverse_iterator<_IteratorL>& __x,
            |     ^~~~~~~~
      • template argument deduction/substitution failed:
        •   ‘std::_List_iterator<int>’ is not derived from ‘const std::reverse_iterator<_IteratorL>’
          /nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_algo.h:1914:50:
           1914 |                                 std::__lg(__last - __first) * 2,
                |                                           ~~~~~~~^~~~~~~~~
    • candidate 2: ‘template<class _IteratorL, class _IteratorR> constexpr decltype ((__x.base() - __y.base())) std::operator-(const move_iterator<_IteratorL>&, const move_iterator<_IteratorR>&)’
      /nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_iterator.h:1798:5:
       1798 |     operator-(const move_iterator<_IteratorL>& __x,
            |     ^~~~~~~~
      • template argument deduction/substitution failed:
        •   ‘std::_List_iterator<int>’ is not derived from ‘const std::move_iterator<_IteratorL>’
          /nix/store/w8sz77p336f9v87mqh5p50hiip1mz80w-gcc-16.2.0/include/c++/16.2.0/bits/stl_algo.h:1914:50:
           1914 |                                 std::__lg(__last - __first) * 2,
                |                                           ~~~~~~~^~~~~~~~~
```

出错的是 `std::__lg(__last - __first) * 2`。`std::sort` 开始之前要根据元素个数算出递归深度的上限，而 `list` 的迭代器不支持减法。看到 `_List_iterator` 和 `operator-` 一起出现，改用 `l.sort()` 就行。

## 插入：不用找位置时 list 才快

“链表中间插入快”省略了一个前提：你已经拿着那个位置的迭代器。基准把两种情况分开测：

```cpp
// 位置已知：mid 在计时之前就找好了
l.insert(mid, i);

// 位置随机：每次都从头走过去
l.insert(std::next(l.begin(), dist(rng)), i);
```

`insert` 本身只分配一个节点、改四个指针，是 $O(1)$。慢的是 `std::next`：平均要走 50 万步，2000 次就是 $10^9$ 步。

`vector` 的插入也是 $O(N)$，要把后面的元素整体后移一格。但它定位只需要一次加法，搬的又是连续内存，搬一个 `int` 比沿着链表走一步便宜得多，所以位置随机时胜负就反过来了。

头部插入是位置永远已知的特例。`vector` 没有 `push_front`，只能写 `v.insert(v.begin(), x)`，插 $N$ 次一共要移动约 $N^2/2$ 个元素；`list` 每次 `push_front` 都是 $O(1)$。

## splice：整条链表搬家是 O(1)

`splice` 把节点从一条链表上摘下来，接到另一条上，不拷贝元素，也不分配内存。它有三种用法，复杂度并不一样：

```cpp
a.splice(a.begin(), b);                  // 搬整条：O(1)
a.splice(a.begin(), b, it);              // 搬 it 指向的一个节点：O(1)
a.splice(a.begin(), b, first, b.end());  // 从另一条链表搬一段：O(N)
```

搬整条只需要改首尾的几个指针，和元素个数无关。`vector` 要把元素逐个拷贝或移动过去，是 $O(N)$，所以元素越多，差距越大。有一个例外：目标是空的时候，`vector` 直接移动赋值也是 $O(1)$。`splice` 的优势在于目标里可以已经有元素。

第三种用法是我以前想错的地方，我以为只要是 `splice` 就是 $O(1)$。C++11 起，标准要求 `size()` 是 $O(1)$，链表必须一直记着自己有多少个元素，搬一段之前就得先数清楚这段有几个。在 libstdc++ 里，这是[一行 `std::distance(__first, __last)`](https://github.com/gcc-mirror/gcc/blob/releases/gcc-16.2.0/libstdc%2B%2B-v3/include/bits/stl_list.h#L2194)。数一遍就是遍历一遍，于是它输给了 `vector` 的连续拷贝。

## 迭代器一直有效：可以当句柄存起来

`vector` 扩容时，所有迭代器都会失效；不扩容时，插入或删除位置之后的迭代器也会失效（[vector 那篇](/posts/vector-in-cpp/#迭代器失效连续内存的代价)里有复现）。`list` 的节点从不搬家，插入和 `splice` 不影响任何迭代器，删除只影响指向被删元素的那一个。

所以可以把 `list` 的迭代器当作句柄存进哈希表，以后直接定位到元素。`stable_handle.cc`：

```cpp
#include <iostream>
#include <list>
#include <string>
#include <unordered_map>
#include <utility>

using Entries = std::list<std::pair<int, std::string>>;

int main() {
  Entries entries = {{1, "one"}, {2, "two"}, {42, "answer"}};
  std::unordered_map<int, Entries::iterator> index;
  for (auto it = entries.begin(); it != entries.end(); ++it) {
    index[it->first] = it;
  }

  entries.push_front({0, "zero"});  // 在前面插入
  entries.erase(index.at(2));       // 删掉相邻的元素
  index.erase(2);
  entries.splice(entries.begin(), entries, index.at(42));  // 挪到最前面

  std::cout << "index.at(42) -> " << index.at(42)->second << "\n";
  for (const auto& [key, value] : entries) {
    std::cout << key << " " << value << "\n";
  }
}
```

编译时加上 `-D_GLIBCXX_DEBUG`，一旦用到失效的迭代器，libstdc++ 就会终止程序：

```text
$ g++ -std=c++20 -Wall -Wextra -D_GLIBCXX_DEBUG stable_handle.cc -o stable_handle
$ ./stable_handle
index.at(42) -> answer
42 answer
0 zero
1 one
```

哈希表省掉了定位，也就省掉了 `list` 最贵的一步，剩下的插入、删除、挪动都是 $O(1)$。LRU 缓存用的就是这个结构：每次命中就把元素 `splice` 到最前面，容量满了就删掉最后一个。

`std::map` 的迭代器同样稳定，但它的顺序由键决定。需要自己安排顺序时，才轮到 `list`。

## 什么时候该用 list

默认用 `std::vector`。遇到下面的情况，我才会考虑 `std::list`：

- 要长期保存指向元素的迭代器，还要自己安排元素的顺序。
- 经常把整条链表并入另一条，或者把已经拿到迭代器的元素挪到别处。

有两个常见的理由，我觉得还不够：

- “经常在中间插入”。先问位置从哪来，如果要靠遍历去找，还是用 `vector`。
- “经常在头部插入”。先试 `std::deque`，它也有 `push_front`，元素分块连续存放。不过这一条我还没有实测。

## 还没测的：更大的元素和 deque

这套基准只用了 `int`，这对 `list` 很不利：每存 4 字节数据，要多付 28 字节。元素越大，这笔开销的比例越低，而 `vector` 每次后移的字节越多。Stroustrup 在 FAQ 里说，他试过大得多的元素，`list` 最终会占上风，但没有写分界点在哪。

所以下一步我想把 `int` 换成 64 字节和 1 KB 的结构体，找出随机位置插入从哪个大小开始由 `list` 获胜。然后把 `std::deque` 也加进头部插入，看看 `list` 赢下的三项里，这一项还保不保得住。

## 参考资料

- [cppreference: std::list](https://en.cppreference.com/w/cpp/container/list)：接口和迭代器失效规则。
- [cppreference: std::list::splice](https://en.cppreference.com/w/cpp/container/list/splice)：三种用法各自的复杂度。
- [libstdc++ `stl_list.h`（GCC 16.2.0）](https://github.com/gcc-mirror/gcc/blob/releases/gcc-16.2.0/libstdc%2B%2B-v3/include/bits/stl_list.h)：哨兵节点和 `splice` 的实现。
- [libstdc++ `stl_algo.h`（GCC 16.2.0）](https://github.com/gcc-mirror/gcc/blob/releases/gcc-16.2.0/libstdc%2B%2B-v3/include/bits/stl_algo.h#L1914)：`std::sort` 计算递归深度上限的那一行。
- [C++ Core Guidelines, SL.con.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rsl-vector)：没有特别的理由，就默认用 `vector`。
- [Bjarne Stroustrup, "Are lists evil?"](https://www.stroustrup.com/bs_faq.html#list)：默认用连续存储，但 `list` 有自己的用处；还有他对更大元素的测试。
