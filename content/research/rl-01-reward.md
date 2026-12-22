+++
title = 'RL 笔记（一）｜奖励与概率更新'
date = 2026-12-21T15:15:28+08:00
draft = false
tags = ['RL']
summary = '模型事先不知道 A 和 B 哪个更好。我们想让它通过一次次尝试，逐渐学会选择成功率更高的动作。'
compact = true
ShowBreadCrumbs = false
+++

模型事先不知道 A 和 B 哪个更好。我们想让它通过一次次尝试，逐渐学会选择成功率更高的动作。
$$
\text{选择动作}\rightarrow\text{获得奖励}\rightarrow\text{调整权重}\rightarrow\text{归一化}\rightarrow\text{再次选择}
$$
**情况一 · 确定性奖励**　假设选 A 一定成功，选 B 一定失败。初始选择概率均为 0.5。成功时给选中的动作加 0.1 的权重，再归一化，失败时不变。用 $(P_A,P_B)$ 记录每次更新后的概率。
$$
\begin{aligned}
(0.5,0.5)&\xrightarrow{\text{A 成功}}(0.6,0.5)
\xrightarrow{\text{归一化}}(0.545,0.455)\\[4pt]
&\xrightarrow{\text{B 失败}}(0.545,0.455)\\[4pt]
&\xrightarrow{\text{A 再次成功并归一化}}(0.587,0.413)
\end{aligned}
$$
只有 A 能得到奖励。随着不断尝试，模型会越来越倾向于选择 A。

**情况二 · 随机性奖励**　假设 A 的成功率为 80%，B 的成功率为 20%。由于前几次尝试运气不好，模型反而更加倾向于选择 B。假设此时 $P_A=0.1$，$P_B=0.9$。
$$
\begin{array}{cccc}
\text{动作} & \text{选择概率} & \text{选中后成功率} & \text{选中且成功的概率}\\ \hline
A & 10\% & 80\% & 10\%\times80\%=8\%\\
B & 90\% & 20\% & 90\%\times20\%=18\%
\end{array}
$$
按这个数字看，模型会不会陷入这样的循环？
$$
\text{更常选 B}\rightarrow\text{B 更常得到奖励}\rightarrow P_B\text{ 继续增大}\rightarrow\text{更常选 B}
$$
光看谁更常得到奖励还不够，还得看**每次成功后，选 A 的概率会改变多少**。沿用上面的更新规则，两种情况分别是
$$
\begin{aligned}
\text{A 成功}\quad &\Delta P_A=\frac{0.1+0.1}{1.1}-0.1\approx+0.08182\\[4pt]
\text{B 成功}\quad &\Delta P_A=\frac{0.1}{1.1}-0.1\approx-0.00909
\end{aligned}
$$
B 更常得到奖励，但 A 成功一次给 $P_A$ 带来的增幅，是 B 成功一次带来的降幅的 9 倍。失败时概率不变，所以这一步的期望变化量为
$$
\mathbb E[\Delta P_A]\approx 0.08\times0.08182-0.18\times0.00909\approx+0.00491
$$
这个例子里，模型虽然偏向 B，下一步选 A 的概率平均仍会增加。**这是这组数字的巧合，还是算法本身就有这样的纠错能力？**

**环境设置**　成功时奖励 $R=1$，失败时 $R=0$。若 $n>m$，下一步 $P_A$ 平均会变大还是变小？
$$
\begin{array}{ccc}
\text{动作} & \text{模型选择它的概率} & \text{选中后成功的概率}\\ \hline
A & p & n\\
B & 1-p & m
\end{array}
$$
**更新幅度**　是关于R的函数$f(R)$, 每次更新的幅度，和决定是否更新的$n , m$无关，给选中的动作加上 $\alpha R$，再将两个动作的权重都除以新的总和 $1+\alpha R$，其中 $\alpha>0$。
$$
P_A^{\text{new}}=
\begin{cases}
\dfrac{p+\alpha R}{1+\alpha R}, & \text{选 A}\\[4pt]
\dfrac{p}{1+\alpha R}, & \text{选 B}
\end{cases}
$$
**期望变化量推导**　令 $\Delta P_A=P_A^{\text{new}}-p$。把每种情况发生的概率和它带来的变化量分开看。
$$
\begin{array}{ccc}
\text{事件} & \text{发生概率} & \Delta P_A\\ \hline
\text{选 A，成功} & pn & +\dfrac{\alpha(1-p)}{1+\alpha}\\[4pt]
\text{选 A，失败} & p(1-n) & 0\\[4pt]
\text{选 B，成功} & (1-p)m & -\dfrac{\alpha p}{1+\alpha}\\[4pt]
\text{选 B，失败} & (1-p)(1-m) & 0
\end{array}
$$
将每种情况的发生概率乘以对应的变化量，再求和。
$$
\begin{aligned}
\mathbb E[\Delta P_A]
&=pn\cdot\frac{\alpha(1-p)}{1+\alpha}-(1-p)m\cdot\frac{\alpha p}{1+\alpha}\\[4pt]
&=\frac{\alpha}{1+\alpha}p(1-p)(n-m)
\end{aligned}
$$
那么从我们分情况列一下可以很明显的看到，我们从期望上来看这个算法是明显具有**自动纠错能力**。

{{< rawhtml >}}
<p id="question">但这是不是有点像循环论证？我设计了一个算法，让获得奖励的动作更容易被选中。结果推了一堆公式，好像只是把自己定的规则又证明了一遍。那我到底证明了个啥？</p>
{{< /rawhtml >}}

证明的是 **只要两个动作的选择概率都不为零，无论当前的概率分布$p$ 多么极端，从期望上来看，算法都会向成功率更高的动作倾斜 ($m$ if $m>n$)。**

{{< rawhtml >}}
<p id="exploration"><strong>算法纠错方向的正确性，但没有保证算法实际纠错的能力</strong>
即使算法在期望上具有自动纠错能力，当初始概率分布过于不均衡时，成功率更高的动作也可能因为被选中的概率过低，而长期无法获得奖励。与此同时，成功率较低的动作可能因为被频繁选择而不断获得奖励，进一步压缩前者被选择的概率。</p>
<p>这就导致了<strong>探索不足(Insufficient Exploration)</strong> 的问题。</p>
{{< /rawhtml >}}
