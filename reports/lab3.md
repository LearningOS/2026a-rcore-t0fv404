# 实验过程

syscall 的系统调用维护无需多说，与上一节比较大的区别在于mmap和munmap的实现改成了memory_set和page_table多出来的api。spawn的实现可以直接仿照new，fork，exec来实现。stride只需要在tcb的inner中添加优先级和stride，接着按照题目描述实现即可。

# QA

## Q1

Q：实际情况是轮到 p1 执行吗？为什么？
A：不是，因为溢出后 p2 的值为 4，p2 继续执行

## Q2
Q：为什么？尝试简单说明（不要求严格证明）。
A：MAX进程的优先级为p1，MIN进程优先级为p2，简单转化可得要证 p2-p1/p1p2 <= 1/2，那么可证 p2-p1/p1p2 < p2/p1p2 = 1/p1 <= 1/2

Q：已知以上结论，考虑溢出的情况下，可以为 `Stride` 设计特别的比较器，让 `BinaryHeap<Stride>` 的 `pop` 方法能返回真正最小的 `Stride`。补全下列代码中的 `partial_cmp` 函数，假设两个 `Stride` 永远不会相等。
A：
```rust
use core::cmp::Ordering;

struct Stride(u64);

impl PartialOrd for Stride {
    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        let diff = (self.0 - other.0).abs();
        if diff < 255 / 2 {
            if self.0 > other.0 {
                return Ordering::Greater;
            }
            return Ordering::Less;
        } else {
            if self.0 < other.0 {
                return Ordering::Less;
            }
            return Ordering::Greater;
        }
    }
}

impl PartialEq for Stride {
    fn eq(&self, other: &Self) -> bool {
        false
    }
}
```

# 荣誉准则

在完成本次实验的过程（含此前学习的过程）中，我曾分别与 以下各位 就（与本次实验相关的）以下方面做过交流，还在代码中对应的位置以注释形式记录了具体的交流对象及内容：

询问了 deepseekv4 flash，关于 STRIDE_MAX 和 STRIDE_MIN 这两个不明所以的词的语境含义

此外，我也参考了 以下资料 ，还在代码中对应的位置以注释形式记录了具体的参考来源及内容：

无

3. 我独立完成了本次实验除以上方面之外的所有工作，包括代码与文档。 我清楚地知道，从以上方面获得的信息在一定程度上降低了实验难度，可能会影响起评分。

4. 我从未使用过他人的代码，不管是原封不动地复制，还是经过了某些等价转换。 我未曾也不会向他人（含此后各届同学）复制或公开我的实验代码，我有义务妥善保管好它们。 我提交至本实验的评测系统的代码，均无意于破坏或妨碍任何计算机系统的正常运转。 我清楚地知道，以上情况均为本课程纪律所禁止，若违反，对应的实验成绩将按“-100”分计。