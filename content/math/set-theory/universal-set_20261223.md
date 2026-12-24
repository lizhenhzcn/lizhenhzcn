---
title: 绝对全集与绝对补集
slug: 
enableToc: false
---

# 
- **作者**：李震
- **作者简介**：莫管他，文自答。遵国法，其余罢。
- **致读者**：文中所用符号一般依照惯例。若读者不知符号的意义，可复制粘贴给AI。AI自可讲解。读者若有不同意见，请您直接发邮件。作者只想求教，不怕失去颜面。
- **作者邮箱**：elvislicn@126.com
- **初稿日期**：2026年11月18日
- **修改日期**：2026年12月23日
- **计划发布日期**：2026年12月24日

---

# 1.绝对全集
$绝对全集是一个集合。$

$对于所有集合，要么是绝对全集的一个元素，要么其所有元素都是绝对全集的元素。$

$用U_a来表示绝对全集。即：$

$$
\forall y \, \big(y=U_a  \leftrightarrow\forall x (x\in U_a \lor x \subseteq U_a )\big)
$$
$也就是，存在U_a，任意x，x\in U_a 或 x \subseteq U_a。$

# 2.绝对补集
$对于\forall x，x的绝对补集的定义需要分两种情况。$

$如果x \in U_a，x的绝对补集是U_a中除去x之外的其余所有元素组成的集合，即\{y \mid y\in U_a \land y \neq x\}。$

$如果x \subseteq U_a，x的绝对补集是U_a中除去x的所有元素之外的其余所有元素组成的集合，即\{y \mid y\in U_a \land y \notin x\}。$

$x的绝对补集用\complement_a x来表示，则有$

$$
\complement_a x =
\begin{cases}
\{y \mid y\in U_a \land y \neq x\}, & x \in U_a\\
\{y \mid y\in U_a \land y \notin x\}, & x \subseteq U_a
\end{cases}
$$

# 3.一些特征

$$
U_a \notin U_a，\, U_a \in^{[0]} U_a，\,U_a = U_a，\,U_a \subseteq U_a
$$


$$
\forall x\,\big(x\in U_a \to (\{x\} \cup U_a= U_a，\,\{x\} \cap U_a =\{x\})\big)
$$
$$
\forall x\,\big(x\subseteq U_a \to (x \cup U_a= U_a，\,x \cap U_a =x)\big)
$$
$$
\forall x\,\big(x\in U_a \to (\{x\} \cup \complement_a x = U_a，\,\{x\} \cap \complement_a x = \varnothing)\big)
$$
$$
\forall x\,\big(x\subseteq U_a \to (x \cup \complement_a x = U_a，\,x \cap \complement_a x = \varnothing)\big)
$$

# 4.一个未想清楚的问题
$空集和绝对全集之间是什么关系？$

# 5.预告
$今后，不再预告。$

## 参考文献
李震(2026).迭代元素.URL = <https://lizhenhzcn.com/math/set-theory/iterated_element_20261216>.

> 注释：已通过 OpenTimestamps 进行区块链时间戳存证。内容发布后，便做TSA存证。