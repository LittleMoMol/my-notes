# 第二章 考点 4 热传导方程柯西问题与 Fourier 变换

> [!note] 对应考试范围
> 对应背诵文档 2-3 与考试重点：“Fourier 变换求解热型方程柯西问题 10 分：关键是学会如何用 Fourier 变换解题”。需要掌握：傅里叶变换及逆变换的定义、基本性质（线性、卷积、导数变换 $\mathcal F[f']=\mathrm i\lambda\mathcal F[f]$）；用傅里叶变换解热传导方程柯西问题的步骤；泊松公式与热核；齐次化原理求非齐次方程柯西问题；二维情形由二维傅里叶变换得到类似公式。

> [!abstract] 核心公式
> - 傅里叶变换与逆变换：
>   $$
>   \widetilde f(\lambda)=\mathcal F[f](\lambda)=\int_{-\infty}^{\infty}f(\xi)\mathrm e^{-\mathrm i\lambda\xi}\,\mathrm d\xi,
>   \qquad
>   f(x)=\mathcal F^{-1}[\widetilde f](x)=\frac{1}{2\pi}\int_{-\infty}^{\infty}\widetilde f(\lambda)\mathrm e^{\mathrm i\lambda x}\,\mathrm d\lambda.
>   $$
> - 性质：$\mathcal F[f']=\mathrm i\lambda\mathcal F[f]$，从而 $\mathcal F[f'']=(\mathrm i\lambda)^2\mathcal F[f]=-\lambda^2\mathcal F[f]$；
>   $\mathcal F[f_1*f_2]=\mathcal F[f_1]\cdot\mathcal F[f_2]$，其中 $f_1*f_2=\displaystyle\int_{-\infty}^{\infty}f_1(x-t)f_2(t)\,\mathrm dt$。
> - 一维热传导方程柯西问题的泊松公式：
>   $$
>   u(x,t)=\frac{1}{2a\sqrt{\pi t}}\int_{-\infty}^{\infty}\varphi(\xi)\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi.
>   $$
>   函数 $\dfrac{1}{2a\sqrt{\pi t}}\mathrm e^{-\frac{x^2}{4a^2t}}$ 称为热核。
> - 非齐次热传导方程柯西问题
>   $$
>   \begin{cases}
>   \dfrac{\partial u}{\partial t}=a^2\dfrac{\partial^2 u}{\partial x^2}+f(x,t),\\
>   u(x,0)=\varphi(x)
>   \end{cases}
>   $$
>   的解为
>   $$
>   u(x,t)=\frac{1}{2a\sqrt{\pi t}}\int_{-\infty}^{\infty}\varphi(\xi)\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi
>   +\frac{1}{2a\sqrt{\pi}}\int_0^t\int_{-\infty}^{\infty}\frac{f(\xi,\tau)}{\sqrt{t-\tau}}\mathrm e^{-\frac{(x-\xi)^2}{4a^2(t-\tau)}}\,\mathrm d\xi\,\mathrm d\tau.
>   $$
> - 齐次化原理：若 $w(x,t;\tau)$ 满足 $w_t=a^2w_{xx}$（$t>\tau$），$w(x,\tau;\tau)=f(x,\tau)$，则零初始条件的非齐次问题解为 $u(x,t)=\displaystyle\int_0^t w(x,t;\tau)\,\mathrm d\tau$。
> - 高斯积分：$\displaystyle\int_{-\infty}^{\infty}\mathrm e^{-y^2}\,\mathrm dy=\sqrt{\pi}$。

---

### 题 1（傅里叶变换的导数性质）

**题干**

设 $f(x)$ 在 $(-\infty,\infty)$ 上连续可导且绝对可积，并且当 $|x|\to\infty$ 时 $f(x)\to0$。定义 $f$ 的傅里叶变换为
$$
\mathcal F[f](\lambda)=\int_{-\infty}^{\infty}f(x)\mathrm e^{-\mathrm i\lambda x}\,\mathrm dx.
$$
证明：
(1) $\mathcal F[f'](\lambda)=\mathrm i\lambda\mathcal F[f](\lambda)$；
(2) $\mathcal F[f''](\lambda)=-\lambda^2\mathcal F[f](\lambda)$。

**答案**

**(1)** 由定义并分部积分（取 $u=\mathrm e^{-\mathrm i\lambda x}$，$\mathrm dv=f'(x)\,\mathrm dx$）：
$$
\begin{aligned}
\mathcal F[f'](\lambda)
&=\int_{-\infty}^{\infty}f'(x)\mathrm e^{-\mathrm i\lambda x}\,\mathrm dx\\
&=\left[f(x)\mathrm e^{-\mathrm i\lambda x}\right]_{-\infty}^{+\infty}
-\int_{-\infty}^{\infty}f(x)\left(-\mathrm i\lambda\mathrm e^{-\mathrm i\lambda x}\right)\,\mathrm dx.
\end{aligned}
$$
由 $|x|\to\infty$ 时 $f(x)\to0$，边界项为零；于是
$$
\mathcal F[f'](\lambda)=\mathrm i\lambda\int_{-\infty}^{\infty}f(x)\mathrm e^{-\mathrm i\lambda x}\,\mathrm dx
=\mathrm i\lambda\mathcal F[f](\lambda).
$$

**(2)** 把 (1) 用于 $f'$：
$$
\mathcal F[f''](\lambda)=\mathcal F[(f')'](\lambda)=\mathrm i\lambda\mathcal F[f'](\lambda)
=\mathrm i\lambda\cdot\mathrm i\lambda\mathcal F[f](\lambda)
=(\mathrm i\lambda)^2\mathcal F[f](\lambda)
=-\lambda^2\mathcal F[f](\lambda).
$$

---

### 题 2（高斯函数的傅里叶变换）

**题干**

设 $\alpha>0$，求 $f(x)=\mathrm e^{-\alpha x^2}$ 的傅里叶变换，即计算
$$
\mathcal F[\mathrm e^{-\alpha x^2}](\lambda)=\int_{-\infty}^{\infty}\mathrm e^{-\alpha x^2}\mathrm e^{-\mathrm i\lambda x}\,\mathrm dx.
$$

**答案**

**第 1 步：指数配方。** 计算
$$
\begin{aligned}
-\alpha x^2-\mathrm i\lambda x
&=-\alpha\left[x^2+\frac{\mathrm i\lambda}{\alpha}x\right]\\
&=-\alpha\left[\left(x+\frac{\mathrm i\lambda}{2\alpha}\right)^2-\left(\frac{\mathrm i\lambda}{2\alpha}\right)^2\right]\\
&=-\alpha\left(x+\frac{\mathrm i\lambda}{2\alpha}\right)^2+\alpha\cdot\frac{(\mathrm i\lambda)^2}{4\alpha^2}\\
&=-\alpha\left(x+\frac{\mathrm i\lambda}{2\alpha}\right)^2-\frac{\lambda^2}{4\alpha}.
\end{aligned}
$$
因此
$$
\mathcal F[\mathrm e^{-\alpha x^2}](\lambda)
=\mathrm e^{-\frac{\lambda^2}{4\alpha}}\int_{-\infty}^{\infty}\mathrm e^{-\alpha\left(x+\frac{\mathrm i\lambda}{2\alpha}\right)^2}\,\mathrm dx.
$$

**第 2 步：计算高斯型积分。** 与背诵文档 2-3-2 中对 $\mathrm e^{-a^2\lambda^2t}$ 的逆变换计算相同（用复变函数的柯西积分定理把积分路径平移回实轴），有
$$
\int_{-\infty}^{\infty}\mathrm e^{-\alpha\left(x+\frac{\mathrm i\lambda}{2\alpha}\right)^2}\,\mathrm dx
=\int_{-\infty}^{\infty}\mathrm e^{-\alpha y^2}\,\mathrm dy.
$$
令 $y=\dfrac{z}{\sqrt{\alpha}}$，则 $\mathrm dy=\dfrac{\mathrm dz}{\sqrt{\alpha}}$，故
$$
\int_{-\infty}^{\infty}\mathrm e^{-\alpha y^2}\,\mathrm dy
=\frac{1}{\sqrt{\alpha}}\int_{-\infty}^{\infty}\mathrm e^{-z^2}\,\mathrm dz
=\frac{1}{\sqrt{\alpha}}\cdot\sqrt{\pi}
=\sqrt{\frac{\pi}{\alpha}}.
$$

**第 3 步：写出结果。**
$$
\boxed{\ \mathcal F[\mathrm e^{-\alpha x^2}](\lambda)=\sqrt{\frac{\pi}{\alpha}}\,\mathrm e^{-\frac{\lambda^2}{4\alpha}}\ }.
$$
特别地，当 $\alpha=\dfrac12$ 时，$\mathcal F[\mathrm e^{-x^2/2}](\lambda)=\sqrt{2\pi}\mathrm e^{-\lambda^2/2}$。

---

### 题 3（用傅里叶变换推导热传导方程柯西问题的泊松公式）

**题干**

用傅里叶变换求解齐次热传导方程的柯西问题
$$
\begin{cases}
\dfrac{\partial u}{\partial t}=a^2\dfrac{\partial^2 u}{\partial x^2} & (-\infty<x<\infty,\ t>0),\\[6pt]
u(x,0)=\varphi(x) & (-\infty<x<\infty),
\end{cases}
$$
推导出解的泊松公式
$$
u(x,t)=\frac{1}{2a\sqrt{\pi t}}\int_{-\infty}^{\infty}\varphi(\xi)\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi.
$$

**答案**

**第 1 步：关于 $x$ 作傅里叶变换。** 记
$$
\widetilde u(\lambda,t)=\mathcal F[u(\cdot,t)](\lambda)=\int_{-\infty}^{\infty}u(x,t)\mathrm e^{-\mathrm i\lambda x}\,\mathrm dx,
$$
$$
\widetilde\varphi(\lambda)=\mathcal F[\varphi](\lambda).
$$
把 $t$ 看作参数。由题 1，
$$
\mathcal F\left[\frac{\partial u}{\partial t}\right]
=\frac{\mathrm d}{\mathrm dt}\widetilde u(\lambda,t)
\quad\left(\text{因为 }\frac{\mathrm d}{\mathrm dt}\int_{-\infty}^{\infty}u(x,t)\mathrm e^{-\mathrm i\lambda x}\mathrm dx=\int_{-\infty}^{\infty}\frac{\partial u}{\partial t}\mathrm e^{-\mathrm i\lambda x}\mathrm dx\right),
$$
$$
\mathcal F\left[\frac{\partial^2 u}{\partial x^2}\right]
=\mathcal F[(u_x)_x]
=\mathrm i\lambda\cdot\mathcal F[u_x]
=(\mathrm i\lambda)^2\widetilde u
=-\lambda^2\widetilde u.
$$
故方程化为
$$
\frac{\mathrm d\widetilde u}{\mathrm dt}=-a^2\lambda^2\widetilde u.
$$

**第 2 步：解常微分方程的柯西问题。** 初始条件变为
$$
\widetilde u(\lambda,0)=\widetilde\varphi(\lambda).
$$
方程 $\dfrac{\mathrm d\widetilde u}{\mathrm dt}=-a^2\lambda^2\widetilde u$ 的通解为 $\widetilde u(\lambda,t)=C\mathrm e^{-a^2\lambda^2t}$。由初始条件 $C=\widetilde\varphi(\lambda)$，得
$$
\widetilde u(\lambda,t)=\widetilde\varphi(\lambda)\mathrm e^{-a^2\lambda^2t}.
$$

**第 3 步：对 $\lambda$ 作傅里叶逆变换。** 由卷积的傅里叶变换性质
$$
\mathcal F^{-1}\left[\widetilde\varphi(\lambda)\mathrm e^{-a^2\lambda^2t}\right]
=\mathcal F^{-1}[\widetilde\varphi(\lambda)]*\mathcal F^{-1}[\mathrm e^{-a^2\lambda^2t}]
=\varphi(x)*K(x,t),
$$
其中
$$
K(x,t)=\mathcal F^{-1}[\mathrm e^{-a^2\lambda^2t}](x)
=\frac{1}{2\pi}\int_{-\infty}^{\infty}\mathrm e^{-a^2\lambda^2t}\mathrm e^{\mathrm i\lambda x}\,\mathrm d\lambda.
$$
由背诵文档 2-3-2 第 3、4 步的计算（配方 $\mathrm e^{-a^2t(\lambda-\frac{\mathrm i x}{2a^2t})^2}\mathrm e^{-\frac{x^2}{4a^2t}}$ 并用柯西积分定理及高斯积分 $\int_{-\infty}^{\infty}\mathrm e^{-y^2}\mathrm dy=\sqrt\pi$），得
$$
K(x,t)=\frac{1}{2a\sqrt{\pi t}}\mathrm e^{-\frac{x^2}{4a^2t}}.
$$

**第 4 步：写出卷积，得到泊松公式。**
$$
\begin{aligned}
u(x,t)&=(\varphi*K)(x,t)\\
&=\int_{-\infty}^{\infty}\varphi(\xi)K(x-\xi,t)\,\mathrm d\xi\\
&=\frac{1}{2a\sqrt{\pi t}}\int_{-\infty}^{\infty}\varphi(\xi)\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi.
\end{aligned}
$$
这就是所求的泊松公式。右端积分称为泊松积分，$K(x,t)=\dfrac{1}{2a\sqrt{\pi t}}\mathrm e^{-\frac{x^2}{4a^2t}}$ 称为热核。

---

### 题 4（柯西问题：初始温度为高斯函数）

**题干**

用热传导方程柯西问题的泊松公式求解
$$
\begin{cases}
\dfrac{\partial u}{\partial t}=a^2\dfrac{\partial^2 u}{\partial x^2} & (-\infty<x<\infty,\ t>0),\\
u(x,0)=\mathrm e^{-x^2} & (-\infty<x<\infty).
\end{cases}
$$

**答案**

**第 1 步：写出泊松积分。**
$$
u(x,t)=\frac{1}{2a\sqrt{\pi t}}\int_{-\infty}^{\infty}\mathrm e^{-\xi^2}\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi.
$$

**第 2 步：指数配方。** 计算指数（暂省略前面乘子）：
$$
\begin{aligned}
-\xi^2-\frac{(x-\xi)^2}{4a^2t}
&=-\xi^2-\frac{x^2-2x\xi+\xi^2}{4a^2t}\\
&=-\left(1+\frac{1}{4a^2t}\right)\xi^2+\frac{x}{2a^2t}\xi-\frac{x^2}{4a^2t}.
\end{aligned}
$$
记
$$
A=1+\frac{1}{4a^2t}=\frac{4a^2t+1}{4a^2t},\qquad
B=\frac{x}{2a^2t},\qquad
C=-\frac{x^2}{4a^2t}.
$$
则被积函数为 $\mathrm e^{-A\xi^2+B\xi+C}$。

**第 3 步：用高斯积分公式。** 配平方：
$$
-A\xi^2+B\xi=-A\left(\xi-\frac{B}{2A}\right)^2+\frac{B^2}{4A}.
$$
故
$$
\int_{-\infty}^{\infty}\mathrm e^{-A\xi^2+B\xi+C}\,\mathrm d\xi
=\mathrm e^{\frac{B^2}{4A}+C}\int_{-\infty}^{\infty}\mathrm e^{-A\left(\xi-\frac{B}{2A}\right)^2}\,\mathrm d\xi
=\mathrm e^{\frac{B^2}{4A}+C}\cdot\sqrt{\frac{\pi}{A}}.
$$

**第 4 步：计算各因子。**

首先
$$
\frac{B^2}{4A}
=\frac{\dfrac{x^2}{4a^4t^2}}{4\cdot\dfrac{4a^2t+1}{4a^2t}}
=\frac{x^2}{4a^4t^2}\cdot\frac{4a^2t}{4(4a^2t+1)}
=\frac{x^2}{4a^2t(4a^2t+1)}.
$$
于是
$$
\frac{B^2}{4A}+C
=\frac{x^2}{4a^2t(4a^2t+1)}-\frac{x^2}{4a^2t}
=\frac{x^2}{4a^2t}\left[\frac{1}{4a^2t+1}-1\right]
=\frac{x^2}{4a^2t}\cdot\frac{-4a^2t}{4a^2t+1}
=-\frac{x^2}{4a^2t+1}.
$$
其次
$$
\sqrt{\frac{\pi}{A}}
=\sqrt{\frac{4\pi a^2t}{4a^2t+1}}
=\frac{2a\sqrt{\pi t}}{\sqrt{4a^2t+1}}.
$$
因此
$$
\int_{-\infty}^{\infty}\mathrm e^{-\xi^2}\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi
=\frac{2a\sqrt{\pi t}}{\sqrt{4a^2t+1}}\mathrm e^{-\frac{x^2}{4a^2t+1}}.
$$

**第 5 步：代入泊松公式。**
$$
u(x,t)=\frac{1}{2a\sqrt{\pi t}}\cdot\frac{2a\sqrt{\pi t}}{\sqrt{4a^2t+1}}\mathrm e^{-\frac{x^2}{4a^2t+1}}
=\boxed{\ \frac{1}{\sqrt{4a^2t+1}}\mathrm e^{-\frac{x^2}{4a^2t+1}}\ }.
$$
验证：$t=0$ 时 $u(x,0)=\mathrm e^{-x^2}$；当 $t\to\infty$ 时 $u\to0$（热量扩散到无穷远）。

---

### 题 5（非齐次柯西问题：自由项为常数）

**题干**

求解
$$
\begin{cases}
\dfrac{\partial u}{\partial t}=a^2\dfrac{\partial^2 u}{\partial x^2}+1 & (-\infty<x<\infty,\ t>0),\\[6pt]
u(x,0)=0 & (-\infty<x<\infty).
\end{cases}
$$

**答案**

**第 1 步：写出非齐次柯西问题的解的公式。** 由背诵文档 2-3-2，零初始条件的非齐次柯西问题解为
$$
u(x,t)=\frac{1}{2a\sqrt{\pi}}\int_0^t\int_{-\infty}^{\infty}\frac{f(\xi,\tau)}{\sqrt{t-\tau}}\mathrm e^{-\frac{(x-\xi)^2}{4a^2(t-\tau)}}\,\mathrm d\xi\,\mathrm d\tau.
$$
这里 $f\equiv1$，故
$$
u(x,t)=\frac{1}{2a\sqrt{\pi}}\int_0^t\frac{1}{\sqrt{t-\tau}}\left[\int_{-\infty}^{\infty}\mathrm e^{-\frac{(x-\xi)^2}{4a^2(t-\tau)}}\,\mathrm d\xi\right]\mathrm d\tau.
$$

**第 2 步：计算内层积分。** 令
$$
\eta=\frac{\xi-x}{2a\sqrt{t-\tau}},
$$
则
$$
\mathrm d\xi=2a\sqrt{t-\tau}\,\mathrm d\eta,
\qquad
\frac{(x-\xi)^2}{4a^2(t-\tau)}=\eta^2.
$$
当 $\xi$ 从 $-\infty$ 变到 $+\infty$ 时 $\eta$ 也从 $-\infty$ 变到 $+\infty$，故
$$
\int_{-\infty}^{\infty}\mathrm e^{-\frac{(x-\xi)^2}{4a^2(t-\tau)}}\,\mathrm d\xi
=2a\sqrt{t-\tau}\int_{-\infty}^{\infty}\mathrm e^{-\eta^2}\,\mathrm d\eta
=2a\sqrt{t-\tau}\cdot\sqrt\pi.
$$

**第 3 步：对 $\tau$ 积分。**
$$
\begin{aligned}
u(x,t)
&=\frac{1}{2a\sqrt{\pi}}\int_0^t\frac{1}{\sqrt{t-\tau}}\cdot 2a\sqrt{\pi}\sqrt{t-\tau}\,\mathrm d\tau\\
&=\int_0^t\mathrm d\tau\\
&=t.
\end{aligned}
$$
故
$$
\boxed{\ u(x,t)=t\ }.
$$
验证：$u_t=1$，$u_{xx}=0$，故 $u_t=a^2u_{xx}+1$；$u(x,0)=0$。

**另法（齐次化原理）：** 令 $w=w(x,t;\tau)$ 满足 $w_t=a^2w_{xx}$，$w(x,\tau;\tau)=1$。取 $w\equiv1$（常值函数满足方程及初始值 1），则 $u=\displaystyle\int_0^t 1\,\mathrm d\tau=t$。

---

### 题 6（非齐次柯西问题：用齐次化原理求 $f=\mathrm e^{-t}\sin x$）

**题干**

求解
$$
\begin{cases}
\dfrac{\partial u}{\partial t}=\dfrac{\partial^2 u}{\partial x^2}+\mathrm e^{-t}\sin x & (-\infty<x<\infty,\ t>0),\\[6pt]
u(x,0)=0 & (-\infty<x<\infty).
\end{cases}
$$

**答案**

**第 1 步：写出齐次化原理。** 由齐次化原理，令 $w=w(x,t;\tau)$ 是下列问题的解：
$$
\begin{cases}
\dfrac{\partial w}{\partial t}=\dfrac{\partial^2 w}{\partial x^2} & (t>\tau),\\
w(x,\tau;\tau)=\mathrm e^{-\tau}\sin x.
\end{cases}
$$
则
$$
u(x,t)=\int_0^t w(x,t;\tau)\,\mathrm d\tau.
$$

**第 2 步：求 $w$。** 初始资料是 $\sin x$ 乘常数，而 $\sin x$ 满足 $\dfrac{\mathrm d^2}{\mathrm dx^2}(\sin x)=-\sin x$。试取
$$
w(x,t;\tau)=\mathrm e^{-\tau}\mathrm e^{-(t-\tau)}\sin x=\mathrm e^{-t}\sin x.
$$
验证：

- 在 $t=\tau$ 处，$w(x,\tau;\tau)=\mathrm e^{-\tau}\sin x$；
- 对 $t$ 求导：$w_t=-\mathrm e^{-t}\sin x$；
- 对 $x$ 求导两次：$w_{xx}=-\mathrm e^{-t}\sin x$。

故 $w_t=w_{xx}$，满足方程。

**第 3 步：对 $\tau$ 积分。**
$$
u(x,t)=\int_0^t\mathrm e^{-t}\sin x\,\mathrm d\tau
=\mathrm e^{-t}\sin x\int_0^t\mathrm d\tau
=t\mathrm e^{-t}\sin x.
$$
故
$$
\boxed{\ u(x,t)=t\mathrm e^{-t}\sin x\ }.
$$
验证：
$$
u_t=(1-t)\mathrm e^{-t}\sin x,\qquad u_{xx}=-t\mathrm e^{-t}\sin x,
$$
$$
u_t-u_{xx}=(1-t+t)\mathrm e^{-t}\sin x=\mathrm e^{-t}\sin x,
$$
且 $u(x,0)=0$。

---

### 题 7（分段初始温度的柯西问题）

**题干**

设
$$
\varphi(x)=\begin{cases}
1, & |x|<1,\\
0, & |x|\geqslant1.
\end{cases}
$$
求解柯西问题
$$
\begin{cases}
\dfrac{\partial u}{\partial t}=a^2\dfrac{\partial^2 u}{\partial x^2} & (-\infty<x<\infty,\ t>0),\\
u(x,0)=\varphi(x) & (-\infty<x<\infty).
\end{cases}
$$
并求 $u(0,t)$ 的表达式。

**答案**

**第 1 步：写出泊松公式。** 由泊松公式，
$$
u(x,t)=\frac{1}{2a\sqrt{\pi t}}\int_{-\infty}^{\infty}\varphi(\xi)\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi.
$$
由于 $\varphi(\xi)$ 只在 $|\xi|<1$ 内等于 $1$，其余为 $0$，故
$$
u(x,t)=\frac{1}{2a\sqrt{\pi t}}\int_{-1}^{1}\mathrm e^{-\frac{(x-\xi)^2}{4a^2t}}\,\mathrm d\xi.
$$

**第 2 步：求 $u(0,t)$。** 令 $x=0$：
$$
u(0,t)=\frac{1}{2a\sqrt{\pi t}}\int_{-1}^{1}\mathrm e^{-\frac{\xi^2}{4a^2t}}\,\mathrm d\xi.
$$
作换元
$$
\eta=\frac{\xi}{2a\sqrt t},
\qquad
\mathrm d\xi=2a\sqrt t\,\mathrm d\eta,
\qquad
\frac{\xi^2}{4a^2t}=\eta^2.
$$
当 $\xi=-1$ 时 $\eta=-\dfrac{1}{2a\sqrt t}$，当 $\xi=1$ 时 $\eta=\dfrac{1}{2a\sqrt t}$。于是
$$
\begin{aligned}
u(0,t)
&=\frac{1}{2a\sqrt{\pi t}}\int_{-\frac{1}{2a\sqrt t}}^{\frac{1}{2a\sqrt t}}\mathrm e^{-\eta^2}\,2a\sqrt t\,\mathrm d\eta\\
&=\frac{1}{\sqrt\pi}\int_{-\frac{1}{2a\sqrt t}}^{\frac{1}{2a\sqrt t}}\mathrm e^{-\eta^2}\,\mathrm d\eta\\
&=\frac{2}{\sqrt\pi}\int_0^{\frac{1}{2a\sqrt t}}\mathrm e^{-\eta^2}\,\mathrm d\eta,
\end{aligned}
$$
最后一步用了被积函数 $\mathrm e^{-\eta^2}$ 是偶函数。因此
$$
\boxed{\ u(0,t)=\frac{2}{\sqrt\pi}\int_0^{\frac{1}{2a\sqrt t}}\mathrm e^{-\eta^2}\,\mathrm d\eta\ }.
$$
当 $t\to\infty$ 时，上限 $\dfrac{1}{2a\sqrt t}\to0$，$u(0,t)\to0$，与热传导使温度逐渐扩散稀释的物理现象一致。

---

### 题 8（二维热传导方程柯西问题）

**题干**

利用二维傅里叶变换求解二维热传导方程的柯西问题
$$
\begin{cases}
\dfrac{\partial u}{\partial t}=a^2\left(\dfrac{\partial^2 u}{\partial x^2}+\dfrac{\partial^2 u}{\partial y^2}\right) & (-\infty<x,y<\infty,\ t>0),\\[6pt]
u(x,y,0)=\varphi(x,y) & (-\infty<x,y<\infty).
\end{cases}
$$

**答案**

**第 1 步：作二维傅里叶变换。** 由背诵文档 2-3-1 中多个自变量函数的傅里叶变换，
$$
\widetilde u(\lambda_1,\lambda_2,t)=\int_{-\infty}^{\infty}\int_{-\infty}^{\infty}u(x,y,t)\mathrm e^{-\mathrm i(\lambda_1x+\lambda_2y)}\,\mathrm dx\,\mathrm dy,
$$
$$
\widetilde\varphi(\lambda_1,\lambda_2)=\int_{-\infty}^{\infty}\int_{-\infty}^{\infty}\varphi(x,y)\mathrm e^{-\mathrm i(\lambda_1x+\lambda_2y)}\,\mathrm dx\,\mathrm dy.
$$
由题 1 的导数性质（分别对 $x$、$y$ 作变换），
$$
\mathcal F[u_{xx}]=(\mathrm i\lambda_1)^2\widetilde u=-\lambda_1^2\widetilde u,\qquad
\mathcal F[u_{yy}]=(\mathrm i\lambda_2)^2\widetilde u=-\lambda_2^2\widetilde u.
$$
故方程化为
$$
\frac{\mathrm d\widetilde u}{\mathrm dt}=-a^2(\lambda_1^2+\lambda_2^2)\widetilde u.
$$

**第 2 步：解常微分方程。** 初始条件 $\widetilde u(\lambda_1,\lambda_2,0)=\widetilde\varphi(\lambda_1,\lambda_2)$，故
$$
\widetilde u(\lambda_1,\lambda_2,t)=\widetilde\varphi(\lambda_1,\lambda_2)\mathrm e^{-a^2(\lambda_1^2+\lambda_2^2)t}.
$$
注意
$$
\mathrm e^{-a^2(\lambda_1^2+\lambda_2^2)t}
=\mathrm e^{-a^2\lambda_1^2t}\cdot\mathrm e^{-a^2\lambda_2^2t}.
$$

**第 3 步：作二维傅里叶逆变换。** 由题 3 的一维结果，
$$
\mathcal F^{-1}\left[\mathrm e^{-a^2\lambda_1^2t}\right](x)=\frac{1}{2a\sqrt{\pi t}}\mathrm e^{-\frac{x^2}{4a^2t}},
\qquad
\mathcal F^{-1}\left[\mathrm e^{-a^2\lambda_2^2t}\right](y)=\frac{1}{2a\sqrt{\pi t}}\mathrm e^{-\frac{y^2}{4a^2t}}.
$$
乘积的逆变换是卷积，故
$$
u(x,y,t)=\frac{1}{4\pi a^2t}\int_{-\infty}^{\infty}\int_{-\infty}^{\infty}
\varphi(\xi,\eta)\mathrm e^{-\frac{(x-\xi)^2+(y-\eta)^2}{4a^2t}}\,\mathrm d\xi\,\mathrm d\eta.
$$
即
$$
\boxed{\
u(x,y,t)=\frac{1}{4\pi a^2t}\iint_{\mathbf R^2}\varphi(\xi,\eta)\mathrm e^{-\frac{(x-\xi)^2+(y-\eta)^2}{4a^2t}}\,\mathrm d\xi\,\mathrm d\eta
\ }.
$$

---

### 题 9（用傅里叶变换证明总热量守恒）

**题干**

设 $u(x,t)$ 是齐次热传导方程柯西问题
$$
\begin{cases}
\dfrac{\partial u}{\partial t}=a^2\dfrac{\partial^2 u}{\partial x^2} & (-\infty<x<\infty,\ t>0),\\
u(x,0)=\varphi(x)
\end{cases}
$$
的解，其中 $\varphi$ 绝对可积且 $u$ 关于 $x$ 绝对可积。利用傅里叶变换证明
$$
\int_{-\infty}^{\infty}u(x,t)\,\mathrm dx=\int_{-\infty}^{\infty}\varphi(x)\,\mathrm dx\qquad(t>0).
$$

**答案**

**第 1 步：利用傅里叶变换表达式。** 由题 3 的求解过程，
$$
\widetilde u(\lambda,t)=\widetilde\varphi(\lambda)\mathrm e^{-a^2\lambda^2t},
$$
其中
$$
\widetilde u(\lambda,t)=\mathcal F[u(\cdot,t)](\lambda)=\int_{-\infty}^{\infty}u(x,t)\mathrm e^{-\mathrm i\lambda x}\,\mathrm dx.
$$

**第 2 步：令 $\lambda=0$。** 在上式中取 $\lambda=0$：
$$
\widetilde u(0,t)=\widetilde\varphi(0)\mathrm e^{-a^2\cdot0^2\cdot t}=\widetilde\varphi(0).
$$
而
$$
\widetilde u(0,t)=\int_{-\infty}^{\infty}u(x,t)\mathrm e^{0}\,\mathrm dx=\int_{-\infty}^{\infty}u(x,t)\,\mathrm dx,
$$
$$
\widetilde\varphi(0)=\int_{-\infty}^{\infty}\varphi(x)\,\mathrm dx.
$$
故
$$
\int_{-\infty}^{\infty}u(x,t)\,\mathrm dx=\int_{-\infty}^{\infty}\varphi(x)\,\mathrm dx.
$$
这说明热传导过程中总热量守恒（没有热源、边界上无热量流入流出的情形）。

**也可以从方程直接得到：** 对 $u_t=a^2u_{xx}$ 两边关于 $x$ 在 $(-\infty,\infty)$ 上积分：
$$
\frac{\mathrm d}{\mathrm dt}\int_{-\infty}^{\infty}u(x,t)\,\mathrm dx
=a^2\int_{-\infty}^{\infty}u_{xx}\,\mathrm dx
=a^2\left[u_x\right]_{-\infty}^{+\infty}=0
$$
（假设 $u_x$ 在无穷远处趋于零）。
