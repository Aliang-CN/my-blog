---
title: '数学公式测试：KaTeX 渲染'
description: '验证博客中的行内公式、块级公式和公式编号是否正常显示。'
pubDate: '2026-11-08'
---

这是一篇测试文章，用来确认 KaTeX 工作正常。

## 行内公式

质能方程 $E = mc^2$，以及欧拉恒等式 $e^{i\pi} + 1 = 0$。

注意力机制中的缩放因子是 $\frac{1}{\sqrt{d_k}}$。

## 块级公式

Scaled Dot-Product Attention：

$$
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

交叉熵损失：

$$
\mathcal{L} = -\sum_{i=1}^{N} y_i \log \hat{y}_i
$$

## 矩阵与对齐

$$
\begin{aligned}
\nabla_\theta J(\theta) &= \mathbb{E}_{\tau \sim \pi_\theta}\left[\sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t \mid s_t)\, R(\tau)\right] \\
A &= \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}
\end{aligned}
$$

## 带编号的公式

$$
\begin{equation}
p(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)
\end{equation}
$$
