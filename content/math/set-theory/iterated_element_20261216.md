---
title: 迭代元素
slug: /iterated_element
enableToc: false
---

- **作者**：李震
- **作者简介**：莫管他，文自答。遵国法，其余罢。
- **致读者**：文中所用符号一般依照惯例。若读者不知符号的意义，可复制粘贴给AI。AI自可讲解。读者若有不同意见，请您直接发邮件。作者只想求教，不怕失去颜面。
- **作者邮箱**：elvislicn@126.com
- **初稿日期**：2026年12月11日
- **修改日期**：2026年12月16日
- **发布日期**：2026年12月17日


# 1.迭代元素的定义
设$x_n$（$n$是正整数）是一系列集合。若$x_0 \in x_1$，且$x_{j-1} \in x_j$（$j$是正整数且$j \leq n）$，则$x_0$是$x_n$的$n$层迭代元素，记作$x_0 \in^{[n]} x_n$。

当$n=1$时，$x_0 \in^{[1]} x_1$，即$x_0 \in x_1$。也可以说，$x_0$是$x_1$的一层元素。此时，$x_0 \in x_1$可以读作$x_0$跨一层属于$x_1$。注意，不可省去“跨一层”三字。

现增补$n=0$的情况：定义“$\in^{[0]} $”为“$=$”，则$x_0 \in^{[0]} x_0$即$x_0 = x_0$。也可以说，$x_0$是$x_0$自身的同层元素。$x_0 \in^{[0]} x_0$可以读作$x_0$同层属于$x_0$。

相应地，$x_0 \in^{[n]} x_n$也可以读作$x_0$ 跨$n$层属于$x_n$。

一般地，若$0\leq k \leq m \leq n$（$k$、$m$为整数），则$x_k \in^{[m-k]} x_m$。
# 2.举例说明
Enderton（1977）指出，Zermelo和von Neumann相继用集合来表示自然数。这两个方案都运用了迭代元素。

Zermelo在1908 年提议，用$\varnothing,\ \{\varnothing\},\ \{\{\varnothing\}\},\ \dots$作为自然数。
这一系列集合有如下关系：

$$\varnothing \in^{[n]} \underbrace{\{\dots \{\varnothing\}\dots\}}_{n\text{ 层}}$$（$n$是非负整数）

$$\underbrace{\{\dots \{\varnothing\}\dots\}}_{k\text{ 层}} \in^{[m-k]} \underbrace{\{\dots \{\varnothing\}\dots\}}_{m\text{ 层}}$$ （$k$、$m$为整数，且$0\leq k \leq m \leq n$）

后来，von Neumann提出了现已成为标准做法的另一种方案，形式为$0=\varnothing,\quad 1=\{\varnothing\},\quad 2=\{\varnothing,\{\varnothing\}\},\dots$。则有以下关系：

$0 \in^{[n]} n$。

也就是：

$$\varnothing \in^{[0]} \varnothing$$，

$$\varnothing \in^{[1]} \{\varnothing\}$$，

$$\varnothing \in^{[2]} \{\varnothing,\{\varnothing\}\}$$，

$$\dots$$



# 3.预告
今后，不再进行预告。

# 参考文献
Enderton, H. B. (1977). *Elements of set theory*. Academic Press, pp. 67.


> 注释：已通过 OpenTimestamps 进行区块链时间戳存证。内容发布后，便做TSA存证。