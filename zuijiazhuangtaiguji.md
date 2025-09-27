# 数学基础

## 高等代数基础
### 一  刚开始
1. 埃米尔特转置矩阵
   ![alt text](image-21.png)

2. 计算$HPH^{T}$，分别为pxn;nxn;nxp矩阵
    ![alt text](image-22.png)
  
3. 拉普拉斯展开  
   行列式=某一行（列）元素 与该行（列）的代数余子式相乘再相加；
   ![alt text](image-23.png)
   按列或者行展开

4. $|A|=\prod_{i=1}^{n} \lambda_i$  
   
   $|AB|=|A||B|$    AB是方阵且的维度相同
  
5. ![alt text](image-24.png)

  
6. 
   1. 方阵的迹（对角线元素和）：
   $$
   \text{Tr}(A) = \sum_{i} A_{ii} \tag{1.24}
   $$

   2. 方阵的迹等于其特征值的和：
   $$
   \text{Tr}(A) = \sum_{i} \lambda_i \tag{1.25}
   $$

   3. 矩阵乘积的转置：
   $$
   (AB)^{\text{T}} = B^{\text{T}}A^{\text{T}}
   $$

   4.  矩阵乘积的逆：
   $$
   (AB)^{-1} = B^{-1}A^{-1}
   $$

   5.  矩阵乘积的迹的性质：
   $$
   \text{Tr}(AB) = \text{Tr}(BA) \tag{1.26}
   $$

7.   

    1. 实数值列向量的 2 范数（欧几里得范数）：  
$$
   \|\boldsymbol{x}\|_2 = \sqrt{\boldsymbol{x}^{\text{T}}\boldsymbol{x}} = \sqrt{x_1^2 + \dots + x_n^2}
   $$

   1. 矩阵 $(\boldsymbol{x}\boldsymbol{x}^{\text{T}})$的形式：  
   $$
   \boldsymbol{x}\boldsymbol{x}^{\text{T}} = \begin{bmatrix}
   x_1^2 & \dots & x_1x_n \\
   \vdots & \ddots & \vdots \\
   x_nx_1 & \dots & x_n^2
   \end{bmatrix}
   $$

   2. 矩阵 $(\boldsymbol{x}\boldsymbol{x}^{\text{T}})$ 的迹与向量 2 范数平方的关系：  
   $$
   \text{Tr}(\boldsymbol{x}\boldsymbol{x}^{\text{T}}) = x_1^2 + \dots + x_n^2 = \|\boldsymbol{x}\|_2^2
   $$

8.
    特征向量是在变换中方向不变的向量，特征值是他变换的倍数。

9.
  二次型 的展开推导

假设：
- 向量 $\boldsymbol{x}$ 是 $n \times 1$ 列向量：  
  $$\boldsymbol{x} = \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{bmatrix}$$

- 矩阵 $A$ 是 $n \times n$ 对称矩阵（$A = A^{\text{T}}$，即 $a_{ij} = a_{ji}$）：  
  $$A = \begin{bmatrix} 
  a_{11} & a_{12} & \dots & a_{1n} \\ 
  a_{21} & a_{22} & \dots & a_{2n} \\ 
  \vdots & \vdots & \ddots & \vdots \\ 
  a_{n1} & a_{n2} & \dots & a_{nn} 
  \end{bmatrix}$$

步骤 1：计算 $A\boldsymbol{x}$（矩阵乘向量）
矩阵 $A$ 与向量 $\boldsymbol{x}$ 相乘，结果为 $n \times 1$ 列向量：  
$$A\boldsymbol{x} = \begin{bmatrix}
a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n \\
a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n \\
\vdots \\
a_{n1}x_1 + a_{n2}x_2 + \dots + a_{nn}x_n
\end{bmatrix}$$

步骤 2：计算 $\boldsymbol{x}^{\text{T}}(A\boldsymbol{x})$（行向量乘列向量）
$\boldsymbol{x}^{\text{T}}$ 是 $1 \times n$ 行向量：$\boldsymbol{x}^{\text{T}} = \begin{bmatrix} x_1 & x_2 & \dots & x_n \end{bmatrix}$  

两者相乘为标量（点积）：  
$$\begin{aligned}
\boldsymbol{x}^{\text{T}}(A\boldsymbol{x}) &= \begin{bmatrix} x_1 & x_2 & \dots & x_n \end{bmatrix} \begin{bmatrix}
a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n \\
a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n \\
\vdots \\
a_{n1}x_1 + a_{n2}x_2 + \dots + a_{nn}x_n
\end{bmatrix} \\
&= x_1(a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n) + x_2(a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n) + \dots + x_n(a_{n1}x_1 + a_{n2}x_2 + \dots + a_{nn}x_n)
\end{aligned}$$

步骤 3：展开并利用对称性化简
展开后结合 $a_{ij} = a_{ji}$ 合并交叉项，最终得：  
$$\boldsymbol{x}^{\text{T}}A\boldsymbol{x} = \sum_{i=1}^n a_{ii}x_i^2 + 2\sum_{1 \leq i < j \leq n} a_{ij}x_ix_j$$

### 二、对称矩阵正定性与二次型的关系

#### 1. 正定矩阵（Positive Definite）
- 定义：对所有非零向量 $\boldsymbol{x}$，有 $\boldsymbol{x}^{\text{T}}A\boldsymbol{x} > 0$
- 等价条件：矩阵所有特征值 $\lambda_i > 0$

#### 2. 半正定矩阵（Positive Semi-Definite）
- 定义：对所有非零向量 $\boldsymbol{x}$，有 $\boldsymbol{x}^{\text{T}}A\boldsymbol{x} \geq 0$（允许存在非零 $\boldsymbol{x}$ 使等式成立）
- 等价条件：矩阵所有特征值 $\lambda_i \geq 0$（至少一个为 0）

#### 3. 负定矩阵（Negative Definite）
- 定义：对所有非零向量 $\boldsymbol{x}$，有 $\boldsymbol{x}^{\text{T}}A\boldsymbol{x} < 0$
- 等价条件：矩阵所有特征值 $\lambda_i < 0$

#### 4. 半负定矩阵（Negative Semi-Definite）
- 定义：对所有非零向量 $\boldsymbol{x}$，有 $\boldsymbol{x}^{\text{T}}A\boldsymbol{x} \leq 0$（允许存在非零 $\boldsymbol{x}$ 使等式成立）
- 等价条件：矩阵所有特征值 $\lambda_i \leq 0$（至少一个为 0）

#### 5. 不定矩阵（Indefinite）
- 定义：存在非零向量 $\boldsymbol{x}_1, \boldsymbol{x}_2$，使 $\boldsymbol{x}_1^{\text{T}}A\boldsymbol{x}_1 > 0$ 且 $\boldsymbol{x}_2^{\text{T}}A\boldsymbol{x}_2 < 0$
- 等价条件：矩阵特征值既有正也有负
###  三、向量的加权

**说明**：
- 普通 2 范数对应 $Q = I$。
- 由于 $Q$ 正定，$x^T Q x > 0$（当 $x \neq 0$），因此可开方得到范数。
- $x^T Q x$ 称为**二次型**，是二次项的函数形式。
- Q正定时，二次型恒正
---

### 四、矩阵的奇异值定义

若 $A$ 是 $n \times m$ 实矩阵，则其奇异值 $\sigma_i$ 满足：

$\sigma_i^2(A) = \lambda_i(A^T A) = \lambda_i(A A^T)\quad$ 

其中 $\lambda_i(\cdot)$ 表示矩阵的第 $i$ 大特征值。

---

### 五、奇异值个数与计算技巧

- $A$ 有 $\min(n, m)$ 个奇异值。
- $A A^T$ 是 $n \times n$ 矩阵，有 $n$ 个特征值；$A^T A$ 是 $m \times m$ 矩阵，有 $m$ 个特征值。
- 若 $n > m$，则 $A A^T$ 的特征值包含 $A^T A$ 的全部特征值，外加 $n - m$ 个零特征值。
- 这些额外的零特征值**不计入** $A$ 的奇异值，因为 $A$ 只有 $\min(n, m)$ 个奇异值。

### 正定、二次型与 $A^TA$ 的关系

### 基本概念总结
#### 1. 二次型 (Quadratic Form)
对于对称矩阵 $A$ 和向量 $x$，二次型定义为：
\[
Q(x) = x^T A x
\]
这是一个标量值函数

#### 2. 正定矩阵 (Positive Definite Matrix)
对称矩阵 $A$ 是正定的，如果对于所有非零向量 $x$：
\[
$x^T A x > 0$
\]

#### 3. $A^TA$ 矩阵
对于任意 $m \times n$ 实矩阵 $A$，$A^TA$ 是 $n \times n$ 对称矩阵。

---

### ${A^TA}$的正定性分析

#### 定理：$A^TA$ 总是半正定的
**证明**：
对于任意向量 $x$，考虑二次型：
\[
$x^T (A^TA) x = (Ax)^T (Ax) = \|Ax\|_2^2 \geq 0$
\]
因为范数的平方总是非负的。

#### ${A^TA}$ 正定的条件：
${A^TA}$ 是正定的 **当且仅当** $A$ 是列满秩的（即 $\text{rank}(A) = n$）。

**解释**：
- 如果 $A$ 列满秩，则 $Ax = 0$ 只有零解
- 因此对于 $x \neq 0$，有 $Ax \neq 0$，从而 $\|Ax\|_2^2 > 0$
- 如果 $A$ 不是列满秩，存在 $x \neq 0$ 使得 $Ax = 0$，则 $x^T A^TA x = 0$

---

#### 三、几何意义与应用

1. 最小二乘法
在线性回归 $Ax = b$ 中，正规方程是：
\[
$A^TA x = A^T b$
\]
当 $A^TA$ 正定时，方程有唯一解：
\[
$x = (A^TA)^{-1} A^T b$
\]

2. 奇异值分解 (SVD)
$A^TA$ 的特征值就是 $A$ 的奇异值的平方：
\[
$\sigma_i^2(A) = \lambda_i(A^TA)$
\]
正定性保证了这些特征值都是非负的。

3. 马氏距离 (Mahalanobis Distance)
如果 $A^TA$ 正定，可以定义加权范数：
\[
$\|x\|_{A^TA} = \sqrt{x^T A^TA x} = \|Ax\|_2$
\]

---

四、重要性质总结

| 性质 | 描述 | 数学表达 |
|------|------|----------|
| 对称性 | $A^TA$ 总是对称的 | $(A^TA)^T = A^TA$ |
| 半正定性 | $A^TA$ 总是半正定的 | $x^T A^TA x \geq 0$ |
| 正定条件 | $A^TA$ 正定 ⇔ $A$ 列满秩 | $\text{rank}(A) = n$ |
| 特征值 | 所有特征值 ≥ 0 | $\lambda_i(A^TA) \geq 0$ |
| 可逆性 | $A^TA$ 可逆 ⇔ $A$ 列满秩 | $\det(A^TA) > 0$ |

---
五、示例分析

示例 1：列满秩情况
设 $A = \begin{bmatrix} 1 & 0 \\ 0 & 2 \\ 1 & 1 \end{bmatrix}$（$3 \times 2$，列满秩）

计算：
\[
$A^TA = \begin{bmatrix} 2 & 1 \\ 1 & 5 \end{bmatrix}$
\]
特征值：$\lambda_1 \approx 5.3 > 0, \lambda_2 \approx 1.7 > 0$ ⇒ **正定**

示例 2：列不满秩情况
设 $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 3 & 6 \end{bmatrix}$（第二列是第一列的 2 倍）

计算：
\[
A^TA = \begin{bmatrix} 14 & 28 \\ 28 & 56 \end{bmatrix}
\]
特征值：$\lambda_1 = 70, \lambda_2 = 0$ ⇒ **半正定**（存在零特征值）

---

六、推广到复矩阵

对于复矩阵 $A$，将 $A^T$ 替换为共轭转置 $A^H$：
- $A^HA$ 是 Hermitian 矩阵（复对称）
- $A^HA$ 是半正定的
- $x^H A^H A x = \|Ax\|_2^2 \geq 0$
- 

### 矩阵逆引理



对于分块矩阵：
$M = \begin{bmatrix} A & B \\ C & D \end{bmatrix}$
其中 $A$ 和 $D$ 可逆

定义

定义两个重要的舒尔补（Schur Complement）：
$E = D - CA^{-1}B \quad (\text{关于 } A \text{ 的舒尔补})$
$F = A - BD^{-1}C \quad (\text{关于 } D \text{ 的舒尔补})$
(1.34)

两种逆矩阵表达式


代入 $F = A - BD^{-1}C$ 和 $E = D - CA^{-1}B$，得到**矩阵逆引理**：
$(A - BD^{-1}C)^{-1} = A^{-1} + A^{-1}B(D - CA^{-1}B)^{-1}CA^{-1}$
(1.38)

---

公式结果，把一个复杂矩阵分解为几个方便求逆的小矩阵

![alt text](image-26.png)



例
- $A$：$n \times n$ 矩阵，已知 $A^{-1}$
- $B$：$n \times p$，$C$：$p \times n$，$D$：$p \times p$
- 且 $p \ll n$（$p$ 远小于 $n$）


计算步骤
$(A + BDC)^{-1} = A^{-1} - A^{-1}B(D^{-1} + CA^{-1}B)^{-1}CA^{-1}$
  
总之就是知道了A的逆，然后构建出A‘
![alt text](image-27.png)
![alt text](image-28.png)


## 矩阵的积分

### 矩阵的积分

矩阵的积分定义为**对矩阵中的每个元素分别进行积分**。

### 定义
设 $A(t) = [a_{ij}(t)]$ 是一个 $m \times n$ 矩阵，其元素是变量 $t$ 的函数。则：
$\int A(t)  dt = \left[ \int a_{ij}(t)  dt \right]$

### 示例
$\int \begin{bmatrix} t & t^2 \\ 3t & e^t \end{bmatrix}  dt =
\begin{bmatrix}
\frac{1}{2}t^2 & \frac{1}{3}t^3 \\
\frac{3}{2}t^2 & e^t
\end{bmatrix} + C$
其中 $C$ 是常数矩阵。

## 矩阵的求导（对标量变量）

矩阵对标量变量 $t$ 的求导，定义为**对每个元素分别求导**。

### 定义
$\frac{d}{dt} A(t) = \left[ \frac{d}{dt} a_{ij}(t) \right]$

### 重要规则
- **乘积法则**：
  $\frac{d}{dt} (A(t) B(t)) = \frac{dA}{dt} B + A \frac{dB}{dt}$
- **逆矩阵的导数**：
  $\frac{d}{dt} (A^{-1}(t)) = -A^{-1} \frac{dA}{dt} A^{-1}$

### 示例
$\frac{d}{dt} \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix} =
\begin{bmatrix} -\sin t & \cos t \\ -\cos t & -\sin t \end{bmatrix}$

## 标量函数对向量的偏导（梯度）

### 梯度定义
对于标量函数 $f(\boldsymbol{x})$，$\boldsymbol{x} = [x_1, \dots, x_n]^T$，梯度为：
$\nabla_{\boldsymbol{x}} f = \frac{\partial f}{\partial \boldsymbol{x}} =
\begin{bmatrix}
\frac{\partial f}{\partial x_1} \\
\vdots \\
\frac{\partial f}{\partial x_n}
\end{bmatrix}$

### 重要公式
- **线性函数**：$f(\boldsymbol{x}) = \boldsymbol{a}^T \boldsymbol{x}$，则 $\frac{\partial f}{\partial \boldsymbol{x}} = \boldsymbol{a}$
- **二次型**：$f(\boldsymbol{x}) = \boldsymbol{x}^T A \boldsymbol{x}$，则：
  $\frac{\partial f}{\partial \boldsymbol{x}} = (A + A^T) \boldsymbol{x}$
  若 $A$ 对称，则简化为 $\frac{\partial f}{\partial \boldsymbol{x}} = 2A\boldsymbol{x}$

## 标量函数对矩阵的偏导
![alt text](image-30.png)

### 梯度定义
对于标量函数 $f(X)$，$X = [x_{ij}]_{m \times n}$，梯度为：
$\nabla_{X} f = \frac{\partial f}{\partial X} =
\begin{bmatrix}
\frac{\partial f}{\partial x_{11}} & \cdots & \frac{\partial f}{\partial x_{1n}} \\
\vdots & \ddots & \vdots \\
\frac{\partial f}{\partial x_{m1}} & \cdots & \frac{\partial f}{\partial x_{mn}}
\end{bmatrix}$

### 重要公式
- **迹的导数**：$f(X) = \text{Tr}(AX)$，则 $\frac{\partial f}{\partial X} = A^T$
- **二次迹**：$f(X) = \text{Tr}(X^T A X)$，则 $\frac{\partial f}{\partial X} = (A + A^T)X$

![alt text](image-31.png)




 
## 线性系统

### 定义
线性系统是指满足**叠加原理**的系统。对于任意输入 $x_1(t)$, $x_2(t)$ 和任意常数 $a$, $b$，系统满足：
$L[a x_1(t) + b x_2(t)] = a L[x_1(t)] + b L[x_2(t)]$

### 数学表示
**状态空间表达式**：
![alt text](image-32.png)
$\dot{x} = A x + B u$  

$y = C x + D u$
其中：
- $x$ 是状态向量
- $u$ 是输入向量
- $y$ 是输出向量
- $A$, $B$, $C$, $D$ 是常数矩阵
```math
x(t) = e^{A(t-t_0)} x(t_0) + \int_{t_0}^t e^{A(t-\tau)} Bu(\tau)  d\tau
```

```math
y(t) = Cx(t) \quad (1.68)
```

![alt text](image-34.png)
### 主要特性
- **齐次性**：$L[ax(t)] = aL[x(t)]$
- **可加性**：$L[x_1(t) + x_2(t)] = L[x_1(t)] + L[x_2(t)]$
- **响应可预测**：全响应 = 零输入响应 + 零状态响应

$$ e^{A0} = I \quad (1.70) $$

这与标量的零次幂类似


$$ e^{At} = \sum_{j=0}^{\infty} \frac{(At)^j}{j!} = L^{-1}[(sI - A)^{-1}] = Qe^{\hat{A}t}Q^{-1} \quad (1.71) $$



$$ \frac{d}{dt} e^{At} = Ae^{At} = e^{At}A \quad (1.72) $$


$$ \hat{A} = 
\begin{bmatrix}
\hat{A}_{11} & 0 & \cdots & 0 \\
0 & \hat{A}_{22} & \cdots & 0 \\
\vdots & \vdots & \ddots & 0 \\
0 & 0 & \cdots & \hat{A}_{nn}
\end{bmatrix} $$

$$ e^{\hat{A}t} = 
\begin{bmatrix}
e^{\hat{A}_{11}} & 0 & \cdots & 0 \\
0 & e^{\hat{A}_{22}} & \cdots & 0 \\
\vdots & \vdots & \ddots & 0 \\
0 & 0 & \cdots & e^{\hat{A}_{nn}}
\end{bmatrix}
\tag{1.73} $$
![alt text](image-35.png)

## 非线性系统

### 定义
不满足叠加原理的系统称为非线性系统。

### 数学表示

**一般形式**：
![alt text](image-33.png)

(2x1)向量$f({x})$的泰勒展开;
![alt text](image-36.png)
![alt text](image-37.png)  

现在我们定义 $D_x^kf$ 为
$$ D_x^k f = \left( \sum_{i=1}^n x_i \frac{\partial}{\partial x_i} f(x) \right)_x \tag{1.88} $$

利用这个定义我们写出 $f(x)$ 的泰勒展开式
$$ f(x) = f(\bar{x}) + D_x f + \frac{1}{2!} D_x^2 f + \frac{1}{3!} D_x^3 f + \cdots \tag{1.89} $$

如果非线性函数 $f(x)$ "足够平滑"，则 $f(x)$ 的高阶导数应该"比较小"。如果围绕一个接近于 $\bar{x}$ 的点 $x$ 展开，则 $\bar{x}$ 将很小，且式 (1.89) 中 $\bar{x}$ 的高阶量将很小。最后，式 (1.89) 的泰勒展开式中的高阶导数又将除以不断增大的分母，它进一步减小了式 (1.89) 中高阶项的大小，这使以下近似成为合理
$$ f(x) \approx f(\bar{x}) + D_x f \approx f(\bar{x}) + \frac{\partial f}{\partial x} \bigg|_{\bar{x}} \bar{x} \approx f(\bar{x}) + A\bar{x} \tag{1.90} $$

其中矩阵 $A$ 是上法方程所定义的矩阵。

![alt text](image-38.png)
工作点展开的线性化量测方程

### 非线性系统线性化符号

 基本系统描述
  原始非线性系统
$\dot{x} = f(x,u,w)$

| 符号 | 含义 | 说明 |
|------|------|------|
| $\dot{x}$ | 状态变量的导数 | 系统动态变化率 |
| $x$ | 系统状态向量 | 描述系统内部状态的变量 |
| $u$ | 控制输入向量 | 外部施加的控制信号 |
| $w$ | 过程噪声或扰动向量 | 系统受到的外部干扰 |
| $f$ | 非线性系统函数 | 描述系统动态特性的函数 |
 
 
  标称点定义
$(\bar{x},\bar{u},\bar{w})$

| 符号 | 含义 | 说明 |
|------|------|------|
| $\bar{x}$ | 标称状态 | 期望的或平衡点状态值 |
| $\bar{u}$ | 标称控制输入 | 在平衡点所需的控制输入 |
| $\bar{w}$ | 标称噪声 | 通常设为0，表示无噪声的理想情况 |

 偏差变量

 偏差定义
| 符号 | 含义 | 计算公式 |
|------|------|----------|
| $\tilde{x}$ | 状态偏差 | $\tilde{x} = x - \bar{x}$ |
| $\tilde{u}$ | 控制输入偏差 | $\tilde{u} = u - \bar{u}$ |
| $\tilde{w}$ | 噪声偏差 | $\tilde{w} = w - \bar{w}$ |

 线性化矩阵（雅可比矩阵）

 偏导数矩阵定义
| 符号 | 含义 | 数学表达式 |
|------|------|------------|
| $A$ | 状态矩阵 | $A = \frac{\partial f}{\partial x}\big\|_0$ |
| $B$ | 输入矩阵 | $B = \frac{\partial f}{\partial u}\big\|_0$ |
| $L$ | 噪声矩阵 | $L = \frac{\partial f}{\partial w}\big\|_0$ |

**注**：下标 `0` 表示在标称点 $(\bar{x},\bar{u},\bar{w})$ 处求值

  线性化过程详解

 步骤1：泰勒展开
在标称点附近进行一阶泰勒展开：
$$ f(x,u,w) \approx f(\bar{x},\bar{u},\bar{w}) + A(x-\bar{x}) + B(u-\bar{u}) + L(w-\bar{w}) $$

 利用标称点性质
在标称点处有：
$$ \dot{\bar{x}} = f(\bar{x},\bar{u},\bar{w}) $$
代入泰勒展开式：
$$ \dot{x} \approx \dot{\bar{x}} + A\tilde{x} + B\tilde{u} + L\tilde{w} $$

 步骤3：得到偏差系统方程
两边同时减去 $\dot{\bar{x}}$：
$$ \dot{x} - \dot{\bar{x}} = A\tilde{x} + B\tilde{u} + L\tilde{w} $$
即：
$$ \dot{\tilde{x}} = A\tilde{x} + B\tilde{u} + L\tilde{w} $$

 实际应用简化

 噪声处理
由于噪声 $w$ 的标称值通常设为0：
- $\bar{w} = 0$
- $\tilde{w} = w - 0 = w$

 最终线性化系统
$$ \dot{\tilde{x}} = A\tilde{x} + B\tilde{u} + Lw $$




## 离散化
### 连续时间系统的离散化

- 实际系统多为连续时间动态模型描述
- 状态估计和控制算法通常在数字电路中实现
- 需要将连续时间系统转化为离散时间系统进行处理

##### 离散化推导过程

**起始点：连续时间系统解**
$$x(t) = e^{A(t-t_0)} x(t_0) + \int_{t_0}^t e^{A(t-\tau)} Bu(\tau) d\tau \tag{1.100}$$

**离散化假设条件：**
1. 设采样时间点$t_k$和$t_{k-1}$
2. 假设在积分区间$[t_{k-1}, t_k]$内：
   - 系统矩阵$A(\tau)$保持恒定
   - 输入矩阵$B(\tau)$保持恒定  
   - 控制输入$u(\tau)$保持恒定

**离散化结果：**
$$x_k = F_{k-1}x_{k-1} + G_{k-1}u_{k-1} \tag{1.102}$$

其中离散系统矩阵定义为：
- $F = e^{A\Delta t}$（状态转移矩阵）
- $G = F \int_0^{\Delta t} e^{-A\tau} d\tau B$（输入转移矩阵）
- $\Delta t = t_k - t_{k-1}$（采样时间间隔）

##### 矩阵积分计算技巧

**当矩阵$A$可逆时的简化计算：**
$$\int_{0}^{\Delta t} e^{-A\tau} d\tau = [I - e^{-A\Delta t}] A^{-1} \tag{1.103}$$

**推导过程：**
1. 利用矩阵指数级数展开：$e^{-A\tau} = \sum_{j=0}^{\infty} \frac{(-A\tau)^j}{j!}$
2. 逐项积分得到幂级数形式
3. 重新组合为指数函数的闭合形式

##### 最终离散化公式

**连续系统矩阵到离散的矩阵变化：***
$$F = e^{A\Delta t}$$
$$G = F[I - e^{-A\Delta t}] A^{-1} B \tag{1.104}$$


**局限：**
- 离散状态$x_k$仅描述采样时刻的状态
- 无法反映连续时间信号在采样间隔内的行为
- 采样定理必须满足：采样频率 > 2倍系统带宽

**计算：**
- 矩阵指数$e^{A\Delta t}$的计算需要数值方法（如Pade近似）
- 当$A$不可逆时需要特殊处理（如广义逆矩阵）
- 采样时间$\Delta t$的选择影响离散化精度和稳定性


## 仿真

 仿真问题描述
**系统方程形式：**
$$\dot{x} = f(x, u, t) \tag{1.105}$$

**仿真目标：**
在数字计算机上求解从初始时间$t_0$到终止时间$t_f$的系统状态：
$$x(t_f) = x(t_0) + \int_{t_0}^{t_f} f[x(t), u(t), t] dt \tag{1.106}$$

**通常简化情况：**
设$t_0 = 0$，则简化为：
$$x(t_f) = x(0) + \int_{0}^{t_f} f[x(t), u(t), t] dt \tag{1.107}$$

  时间离散化方法

**时间区间划分：**
- 将$[0, t_f]$划分为$L$个相等步长
- 时间节点：$t_k = kT, k = 0, \cdots, L$
- 步长：$T = t_f/L$
- 终止时间：$t_f = t_L$

**离散化积分表达式：**
$$x(t_f) = x(t_L) = x(0) + \sum_{k=0}^{L} \int_{t_k}^{t_{k+1}} f[x(t), u(t), t] dt \tag{1.108}$$

 递推求解公式

**相邻时间点关系：**
$$x(t_{n+1}) = x(t_n) + \int_{t_n}^{t_{n+1}} f[x(t), u(t), t] dt \tag{1.110}$$

### 几种积分类型

![alt text](image-39.png)
![alt text](image-41.png)
![alt text](image-40.png)
**梯形积分公式：**
对于积分区间$[t_n, t_{n+1}]$，梯形积分近似为：
$$I(t_n) = \int_{t_n}^{t_{n+1}} f[x(t), u(t), t] dt \approx \frac{T}{2} \left[ f(x_n, u_n, t_n) + f(x_{n+1}, u_{n+1}, t_{n+1}) \right]$$

 实质是不再假设这一段的$f(x)$是不变的，而是在x,x+1线性变化

**状态更新公式：**
$$x_{n+1} = x_n + \frac{T}{2} \left[ f(x_n, u_n, t_n) + f(x_{n+1}, u_{n+1}, t_{n+1}) \right]$$


**梯形积分步骤：**

1. **预测步（欧拉法）：**
   $$x_{n+1}^{(p)} = x_n + T \cdot f(x_n, u_n, t_n)$$

2. **校正步（梯形法）：**
   $$x_{n+1} = x_n + \frac{T}{2} \left[ f(x_n, u_n, t_n) + f(x_{n+1}^{(p)}, u_{n+1}, t_{n+1}) \right]$$


四阶龙格-库塔积分
![alt text](image-42.png)
![alt text](image-43.png)


### 解释
在动态系统模型中，符号 ẋ 表示状态向量 x 对时间 t 的导数，其数学等价形式为 dx/dt。它的物理意义是变化率，描述了系统状态随时间变化的瞬时速率和方向。例如，在一个机械系统中，如果 x 代表位置，那么 ẋ 就代表速度；如果 x 代表速度，那么 ẋ 就代表加速度。

引入这个数学量的根本原因是为了建立描述系统动态行为的微分方程模型。绝大多数物理和工程系统是动态的，其未来状态取决于当前状态。微分方程 ẋ = Ax 正是刻画这种依赖关系的核心工具，它定义了系统的“基因”，说明了当前状态 x 如何决定其变化趋势 ẋ。通过这个方程，我们可以预测系统随时间的演化过程。

具体来说，这个量的重要性体现在两个方面。首先，它使我们能够对系统进行仿真和预测。已知初始状态 x(0) 和微分方程 ẋ = Ax，通过数值积分方法（如欧拉法、龙格-库塔法）就可以计算出未来任意时刻的系统状态。其次，它是分析系统稳定性的基础。系统在受到扰动后是会回归平衡点（稳定），还是会发散（不稳定），其判断准则完全依赖于描述状态变化率的这个微分方程，特别是系统矩阵 A 的特征值性质。

因此，x 是描述系统在某一时刻状况的“状态”量，而 ẋ 是描述该状态“如何变化”的“变化率”量。矩阵 A 则编码了系统内在的物理规律。ẋ = Ax 这个关系式将三者联系起来，构成了动态系统分析与控制设计的理论基础。
在动态系统模型中，符号 ẋ 表示状态向量 x 对时间 t 的导数，其数学等价形式为 dx/dt。它的物理意义是变化率，描述了系统状态随时间变化的瞬时速率和方向。例如，在一个机械系统中，如果 x 代表位置，那么 ẋ 就代表速度；如果 x 代表速度，那么 ẋ 就代表加速度。

引入这个数学量的根本原因是为了建立描述系统动态行为的微分方程模型。绝大多数物理和工程系统是动态的，其未来状态取决于当前状态。微分方程 ẋ = Ax 正是刻画这种依赖关系的核心工具，它定义了系统的“基因”，说明了当前状态 x 如何决定其变化趋势 ẋ。通过这个方程，我们可以预测系统随时间的演化过程。

具体来说，这个量的重要性体现在两个方面。首先，它使我们能够对系统进行仿真和预测。已知初始状态 x(0) 和微分方程 ẋ = Ax，通过数值积分方法（如欧拉法、龙格-库塔法）就可以计算出未来任意时刻的系统状态。其次，它是分析系统稳定性的基础。系统在受到扰动后是会回归平衡点（稳定），还是会发散（不稳定），其判断准则完全依赖于描述状态变化率的这个微分方程，特别是系统矩阵 A 的特征值性质。

因此，x 是描述系统在某一时刻状况的“状态”量，而 ẋ 是描述该状态“如何变化”的“变化率”量。矩阵 A 则编码了系统内在的物理规律。ẋ = Ax 这个关系式将三者联系起来，构成了动态系统分析与控制设计的理论基础。


## 稳定性

### 定义 1：临界稳定
对于一个线性连续时间定常系统，若对于所有时间 $t$ 和所有有界的初始状态 $x(0)$，其状态 $x(t)$ 都是有界的，则该系统**临界稳定**（也称为李雅普诺夫稳定）。

### 定义 2：渐近稳定
对于一个线性连续时间定常系统，若对于所有有界初始状态 $x(0)$，满足：
$$
\lim_{t \to \infty} x(t) = 0 \tag{1.119}
$$
则该系统**渐近稳定**。

### 稳定性关系与内部稳定
由上述两个定义可推出：
- 若系统是渐近稳定的，则必是临界稳定的（即**临界稳定包含渐近稳定**）。
- 临界稳定和渐近稳定都属于**内部稳定**，因为它们的稳定性仅取决于系统的内部状态（与输出无关）。

### 系统状态解的形式
线性连续时间定常系统的状态 $x(t)$ 可表示为：
$$
x(t) = \exp(At) x(0) \tag{1.120}
$$

## 线性系统的能控性、能观性与能稳性/能检性

### 一、能控性

#### 定义
- **连续时间系统**：对任意初始状态 $x(0)$ 和任意 $t > 0$，能控制从初始状态转移到时刻 $t$ 的期望状态，则系统能控。
- **离散时间系统**：对任意初始状态 $x(0)$ 和某个 $k$，能控制从初始状态转移到时刻 $k$ 的期望状态，则系统能控。

#### 判定定理
- **定理9（连续定常系统 $\dot{x} = Ax + Bu$）**：能控性矩阵 $P = \left( B \ AB \ \dots \ A^{n-1}B \right)$，当且仅当 $\rho(P) = n$ 时，系统能控。
- **定理10（连续定常系统）**：当且仅当格兰姆矩阵 $\int_{0}^{t} e^{-A\tau} BB^{\text{T}} e^{-A^{\text{T}}\tau} d\tau$ 对某些 $t \in (0, \infty)$ 正定，系统能控。
- **定理11（连续定常系统）**：当且仅当在某些 $t \in (0, \infty)$，微分李雅普诺夫方程 $\dot{W} = WA^{\text{T}} + AW + BB^{\text{T}}$（$W(0) = 0$）有正定解 $W(t)$，系统能控。
- **定理12（离散定常系统 $x_k = Fx_{k-1} + Gu_{k-1}$）**：能控性矩阵 $P = \left[ G \ FG \ \dots \ F^{n-1}G \right]$，当且仅当 $\rho(P) = n$ 时，系统能控。
- **定理13（离散定常系统）**：当且仅当可控格兰姆矩阵 $\sum_{i=0}^{k} A^{k-i} BB^{\text{T}} (A^{\text{T}})^{k-i}$ 对某些 $k \in (0, \infty)$ 正定，系统能控。
- **定理14（离散定常系统）**：当且仅当在某些 $k \in (0, \infty)$，微分李雅普诺夫方程（斯坦方程）$W_{i+1} = FW_{i}F^{\text{T}} + GG^{\text{T}}$（$W_0 = 0$）有正定解 $W_k$，系统能控。

#### 示例（RLC电路）
系统状态方程：
$$
\begin{bmatrix} \dot{v}_C \\ \dot{i}_L \end{bmatrix} = \begin{bmatrix} -2/RC & 1/C \\ -1/L & 0 \end{bmatrix} \begin{bmatrix} v_C \\ i_L \end{bmatrix} + \begin{bmatrix} 1/RC \\ 1/L \end{bmatrix} u
$$
能控性矩阵 $P = \left[ B \ AB \right] = \begin{bmatrix} 1/RC & 1/LC - 2/R^2C \\ 1/L & -1/RLC \end{bmatrix}$，行列式 $|P| = 1/R^2LC^2 - 1/L^2C$。当 $R \neq \sqrt{L/C}$ 时，$|P| \neq 0$，系统能控。

### 二、能观性

#### 定义
- **连续时间系统**：对任意 $t > 0$ 和所有 $\tau \in [0, t]$，初始状态 $x(0)$ 可由已知输入 $u(\tau)$ 和输出 $y(\tau)$ 唯一确定，则系统能观测。
- **离散时间系统**：对某个 $k$ 和所有 $i \in [0, k]$，初始状态 $x_0$ 可由已知输入 $u_i$ 和输出 $y_i$ 唯一确定，则系统能观测。

#### 判定定理
- **定理15（连续定常系统 $\dot{x} = Ax + Bu, \ y = Cx$）**：能观测矩阵 $Q = \begin{bmatrix} C \\ CA \\ \vdots \\ CA^{n-1} \end{bmatrix}$，当且仅当 $\rho(Q) = n$ 时，系统能观测。
- **定理16（连续定常系统）**：当且仅当能观性格拉姆矩阵 $\int_{0}^{t} e^{A^{\text{T}}\tau} C^{\text{T}} Ce^{A\tau} d\tau$ 对某些 $t \in (0, \infty)$ 正定，系统能观测。
- **定理17（连续定常系统）**：当且仅当在某些 $\tau \in (0, t)$，微分李雅普诺夫方程 $-\dot{W} = WA + A^{\text{T}}W + C^{\text{T}}C$（$W(t) = 0$）有正定解 $W(\tau)$，系统能观测。
- **定理18（离散定常系统 $x_k = Fx_{k-1} + Gu_{k-1}, \ y_k = Hx_k$）**：能观测矩阵 $Q = \begin{bmatrix} H \\ HF \\ \vdots \\ HF^{n-1} \end{bmatrix}$，当且仅当 $\rho(Q) = n$ 时，系统能观测。
- **定理19（离散定常系统）**：当且仅当能观性格拉姆矩阵 $\sum_{i=0}^{k} (F^{\text{T}})^i H^{\text{T}} HF^i$ 对某些 $k \in (0, \infty)$ 正定，系统能观测。
- **定理20（离散定常系统）**：当且仅当在某些 $k \in (0, \infty)$，微分李雅普诺夫方程（斯坦方程）$W_i = F^{\text{T}}W_{i+1}F + H^{\text{T}}H$（$W_k = 0$）有正定解 $W_0$，系统能观测。

#### 示例（RLC电路）
系统状态方程同前，输出方程 $y = \begin{bmatrix} -1 & 0 \end{bmatrix} \begin{bmatrix} v_C \\ i_L \end{bmatrix}$，能观测矩阵 $Q = \begin{bmatrix} C \\ CA \end{bmatrix} = \begin{bmatrix} -1 & 0 \\ 2/RC & -1/C \end{bmatrix}$，行列式 $|Q| = 1/C \neq 0$，系统能观测；若 $R = L = C = 1$，输出方程 $y = \begin{bmatrix} -1 & 1 \end{bmatrix} \begin{bmatrix} v_C \\ i_L \end{bmatrix}$，能观测矩阵 $Q = \begin{bmatrix} -1 & 1 \\ 1 & -1 \end{bmatrix}$，行列式 $|Q| = 0$，系统不可观测。

### 三、能稳性与能检性

#### 定义
- **能稳性**：系统能控，或不可控但不可控模式稳定，则系统能稳。
- **能检性**：系统能观，或不可观但不可观模式稳定，则系统能检。

能控性、能观性由卡尔曼于1959年会议提出，相关成果后发表并完善，是线性系统理论的核心概念。


##  概率理论

###  概率

#### 基本概念
- **样本空间**：随机试验所有可能结果的集合，记为$\Omega$
- **事件**：样本空间的子集，表示某些结果的集合
- **概率公理**：
  1. 非负性：$P(A) \geq 0$
  2. 规范性：$P(\Omega) = 1$
  3. 可列可加性：互斥事件并的概率等于概率之和

#### 重要公式
- **条件概率**：$P(A|B) = \frac{P(A \cap B)}{P(B)}$
- **乘法公式**：$P(A \cap B) = P(A|B)P(B)$
- **全概率公式**：$P(A) = \sum P(A|B_i)P(B_i)$
- **贝叶斯公式**：$P(B_i|A) = \frac{P(A|B_i)P(B_i)}{\sum P(A|B_j)P(B_j)}$

###  随机变量

#### 定义与分类
- **随机变量**：将样本点映射到实数的函数
- **离散型随机变量**：取值可数的随机变量
- **连续型随机变量**：取值充满某个区间的随机变量

#### 描述工具
- **概率质量函数(PMF)**：$p_X(x) = P(X = x)$（离散）
- **概率密度函数(PDF)**：$f_X(x)$，满足$P(a \leq X \leq b) = \int_a^b f_X(x)dx$（连续）
- **分布函数(CDF)**：$F_X(x) = P(X \leq x)$
- **数学期望**：$E[X] = \sum x_ip(x_i)$（离散）或 $\int xf(x)dx$（连续）
- **方差**：$Var(X) = E[(X-E[X])^2]$

### 随机变量的函数变换

#### 变换方法
- **离散型**：$Y = g(X)$，$P(Y=y) = \sum_{x:g(x)=y} P(X=x)$
- **连续型**：
  - 若$g$单调可导：$f_Y(y) = f_X(g^{-1}(y)) \left| \frac{d}{dy}g^{-1}(y) \right|$
  - 一般情况需用雅可比行列式

#### 期望的变换
- $E[g(X)] = \sum g(x_i)p(x_i)$（离散）
- $E[g(X)] = \int g(x)f(x)dx$（连续）

### 多元随机变量

#### 联合分布
- **联合CDF**：$F_{X,Y}(x,y) = P(X \leq x, Y \leq y)$
- **联合PMF/PDF**：$p_{X,Y}(x,y)$ 或 $f_{X,Y}(x,y)$
- **边缘分布**：$f_X(x) = \int f_{X,Y}(x,y)dy$

#### 统计独立
- **定义**：$F_{X,Y}(x,y) = F_X(x)F_Y(y)$ 或 $f_{X,Y}(x,y) = f_X(x)f_Y(y)$
- **性质**：独立则$E[XY] = E[X]E[Y]$，但逆不成立

#### 多变量统计学
- **协方差**：$Cov(X,Y) = E[(X-E[X])(Y-E[Y])]$
- **相关系数**：$\rho_{X,Y} = \frac{Cov(X,Y)}{\sqrt{Var(X)Var(Y)}}$
- **条件分布**：$f_{X|Y}(x|y) = \frac{f_{X,Y}(x,y)}{f_Y(y)}$
- **条件期望**：$E[X|Y=y] = \int xf_{X|Y}(x|y)dx$

###  随机过程

#### 基本概念
- **随机过程**：随时间变化的随机变量族$\{X(t), t \in T\}$
- **分类**：离散时间/连续时间，离散状态/连续状态
- **数字特征**：
  - 均值函数：$m_X(t) = E[【X(t)]$
  - 自相关函数：$R_X(t_1,t_2) = E[X(t_1)X(t_2)]$
  - 自协方差函数：$C_X(t_1,t_2) = Cov(X(t_1), X(t_2))$


### 白噪声和有色噪声


- **白噪声**：对于所有 $t_1 \neq t_2$，随机变量 $X(t_1)$ 与 $X(t_2)$ 相互独立
- **有色噪声**：不满足上述独立性的随机过程

#### 功率谱分析
**维纳-辛钦等式**（连续时间）：
$$S_X(\omega) = \int_{-\infty}^{\infty} R_X(\tau) e^{-j\omega \tau} d\tau$$
$$R_X(\tau) = \frac{1}{2\pi} \int_{-\infty}^{\infty} S_X(\omega) e^{j\omega \tau} d\omega \tag{2.92}$$

**功率定义**：
$$P_X = \frac{1}{2\pi} \int_{-\infty}^{\infty} S_X(\omega) d\omega \tag{2.93}$$

#### 互相关功率谱
两个随机过程 $X(t)$ 和 $Y(t)$ 的互相关：
$$S_{XY}(\omega) = \int_{-\infty}^{\infty} R_{XY}(\tau) e^{-j\omega \tau} d\tau$$
$$R_{XY}(\tau) = \frac{1}{2\pi} \int_{-\infty}^{\infty} S_{XY}(\omega) e^{j\omega \tau} d\omega \tag{2.94}$$

#### 离散随机过程
**功率谱定义**：
$$S_X(\omega) = \sum_{k=-\infty}^{\infty} R_X(k) e^{-j\omega k} \quad \omega \in [-\pi, \pi]$$
$$R_X(k) = \frac{1}{2\pi} \int_{-\infty}^{\infty} S_X(\omega) e^{jk\omega} d\omega \tag{2.95}$$

### 声模拟


生成 $n$ 维随机向量 $w$，满足：
- 均值为零
- 协方差矩阵为给定的 $Q$

#### 特征值分解方法
**协方差矩阵分解**：
$$Q = D \hat{Q} D^T \tag{2.105}$$
其中：
- $\hat{Q} = diag(\mu_1^2, \cdots, \mu_n^2)$ 为特征值对角阵
- $D = [d_1 \cdots d_n]$ 为特征向量矩阵（正交矩阵）

1. **计算特征值**：$\lambda(Q) = \mu_k^2 \quad (k=1,\cdots,n)$
2. **计算特征向量**：构造正交矩阵 $D$，满足 $D^{-1} = D^T$
3. **生成独立随机数**：$v_i = \mu_i r_i$，其中 $r_i$ 是方差为1的独立随机数
4. **变换得到相关噪声**：$w = Dv$

验证
$$E[w^T] = E[D^T w w^T D] = D^T Q D = \hat{Q} = diag(\mu_1^2, \cdots, \mu_n^2) \tag{2.107}$$


# 最小二乘估计

### 常量估计

基于带噪声的测量值估计一个未知常量（或常向量）


 数学模型
- **未知量**：固定的n维向量 $x$（待估计的常量）
- **观测数据**：k维含噪声测量向量 $y$
- **观测方程**：y=Hx+v
  - $H$：观测矩阵（$k \times n$）
  - $v$：测量噪声向量

 标量情况展开
每个测量值 $y_i$ 是 $x$ 的线性组合加噪声：
$$y_i = H_{i1}x_1 + \cdots + H_{in}x_n + v_i \quad (i=1,\cdots,k) \tag{3.1}$$

**测量残差**：$e_y=y-H\hat{x}$

**最优估计原则**：使观测值 $y$ 与预测值 $H\hat{x}$ 之差的**平方和最小**
### 代价函数


**最小二乘准则**：使残差平方和最小
$$J = \varepsilon_{y1}^2 + \cdots + \varepsilon_{yk}^2 = \varepsilon_{y}^T \varepsilon_{y} \tag{3.4}$$

### 代价函数展开
将残差表达式代入代价函数：
$$J = (y - H\hat{x})^T (y - H\hat{x}) = y^T y - \hat{x}^T H^T y - y^T H\hat{x} + \hat{x}^T H^T H\hat{x} \tag{3.5}$$
 最优估计求解
**一阶必要条件**：令代价函数对估计量的偏导为零
$$\frac{\partial J}{\partial \hat{x}} = -y^T H - y^T H + 2\hat{x}^T H^T H = 0 \tag{3.6}$$

**正规方程**：
$$H^T y = H^T H\hat{x}$$

**最小二乘解**：
$$\hat{x} = (H^T H)^{-1} H^T y = H^L y \tag{3.7}$$

其中 $H^L$ 为 $H$ 的左伪逆矩阵。

解的存在性条件
1. **测量数量要求**：$k \geq n$（测量值个数不少于待估参数个数）
2. **线性独立性**：$H$ 矩阵列满秩（测量值之间线性独立）
3. **可逆性**：$H^T H$ 可逆
- **二阶充分条件**：需要验证 $J$ 的二阶导数为半正定
- **凸性保证**：代价函数 $J$ 是关于 $\hat{x}$ 的二次凸函数，驻点即为全局

### 加权


讲解：

用数学形式描述，假设 $ x $ 是一个恒定但是未知的 $ n $ 维向量，$ y $ 是一个 $ k $ 维的测量值向量。我们假设 $ y $ 中的每一个元素都等于 $ x $ 中元素的线性组合与噪声的和，对于 $ y $ 中的每一个元素测量噪声的方差可能是不同的，则

$$
\begin{bmatrix}
y_1 \\
\vdots \\
y_k
\end{bmatrix}
=
\begin{bmatrix}
H_{11} & \cdots & H_{1n} \\
\vdots & \ddots & \vdots \\
H_{k1} & \cdots & H_{kn}
\end{bmatrix}
\begin{bmatrix}
x_1 \\
\vdots \\
x_n
\end{bmatrix}
+
\begin{bmatrix}
v_1 \\
\vdots \\
v_k
\end{bmatrix}
$$

$$
E(v_i^2) = \sigma_i^2 \quad (i = 1, \cdots, k)
$$

假设每个测量值的噪声都是零均值并且相互独立的，则测量噪声的协方差矩阵为

$$
R = E(vv^T) =
\begin{bmatrix}
\sigma_1^2 & \cdots & 0 \\
\vdots & \ddots & \vdots \\
0 & \cdots & \sigma_k^2
\end{bmatrix}
$$

为了求 ${x}$，我们需要使下面的等式最小

$$
J = \frac{\varepsilon_1^2}{\sigma_1^2} + \frac{\varepsilon_2^2}{\sigma_2^2} + \dots + \frac{\varepsilon_k^2}{\sigma_k^2}
$$

注意到我们要使 $\varepsilon_i$ 元素的加权平方和最小。举个例子，如果 ${y_1}$ 是一个噪声较大的测量值，那么我们将不会十分在意使 $ {y_1} $ 和 ${ Hx} $ 之差最小化，因为我们对 ${ y_1} $ 没有足够的信任度。这时候代价函数可以写为

$$
J = \varepsilon^T R^{-1} \varepsilon = (y - Hx)^T R^{-1} (y - Hx)
$$

$$
J = y^T R^{-1} y - x^T H^T R^{-1} y - y^T R^{-1} Hx + x^T H^T R^{-1} Hx
$$

现在计算 $ J $ 关于 $ x $ 的偏导数，并使之为零，以计算出最佳的估计量 $ \hat{x} $：

$$
\frac{\partial J}{\partial x} = -2H^T R^{-1} y + 2H^T R^{-1} H x
$$

令导数为零：

$$
-2H^T R^{-1} y + 2H^T R^{-1} H \hat{x} = 0
$$

得到正规方程：

$$
H^T R^{-1} H \hat{x} = H^T R^{-1} y
$$

求解最优估计量：

$$
\hat{x} = (H^T R^{-1} H)^{-1} H^T R^{-1} y
$$

注意，这种方法要求测量值的噪声矩阵 R 为非奇异的。换句话说，每一个测量值        ${y_i}$ 都应包含噪声，这样这种方法才能成立。

---

合集

$$
y = Hx + v
$$



$$
E(v_i) = 0, \quad E(v_i^2) = \sigma_i^2
$$

$$
R = E(vv^T) =
\begin{bmatrix}
\sigma_1^2 & \cdots & 0 \\
\vdots & \ddots & \vdots \\
0 & \cdots & \sigma_k^2
\end{bmatrix}
$$



$$
J = \frac{\varepsilon_1^2}{\sigma_1^2} + \frac{\varepsilon_2^2}{\sigma_2^2} + \dots + \frac{\varepsilon_k^2}{\sigma_k^2} = \varepsilon^T R^{-1} \varepsilon
$$

$$
\hat{x} = (H^T R^{-1} H)^{-1} H^T R^{-1} y
$$

### 递推估计
#### 线性递推估计的基本形式

线性递推估计器可以写成如下形式：

$$
y_k = H_k x + v_k
$$

$$
\hat{x}_k = \hat{x}_{k-1} + K_k (y_k - H_k \hat{x}_{k-1}) \quad (3.20)
$$

也就是说，我们基于上一步的估计值 $\hat{x}_{k-1}$ 和新获得的测量值 $y_k$ 来计算 $\hat{x}_k$。$K_k$ 是待确定的增益矩阵。而 $(y_k - H_k \hat{x}_{k-1})$ 被称为修正项。如果修正项为零，或者增益矩阵为零，那么估计值的大小在由 $k-1$ 步到 $k$ 步则不会改变。

#### 估计误差无偏性
 
在我们计算最佳增益矩阵 $K_k$ 之前，让我们考虑一下线性递推估计器的估计误差均值。估计误差均值可以表示为

$$
E(\epsilon_{x,k}) = E(x - \hat{x}_k) = E[x - \hat{x}_{k-1} - K_k(y_k - H_k \hat{x}_{k-1})]
$$

$$
= E[\epsilon_{x,k-1} - K_k(H_k x + v_k - H_k \hat{x}_{k-1})]
$$

$$
= E[\epsilon_{x,k-1} - K_kH_k(x - \hat{x}_{k-1}) - K_kv_k]
$$

$$
= (I - K_kH_k)E(\epsilon_{x,k-1}) - K_kE(v_k) \quad (3.21)
$$

所以，如果 $E(v_k) = 0$ 并且 $E(\epsilon_{x,k-1}) = 0$，那么 $E(\epsilon_{x,k}) = 0$。换句话说，如果测量值噪声 $v_k$ 对于所有的 $k$ 都是零均值的，并且 $x$ 的初始估计设置等于 $x$ 的期望值 $[\hat{x}_0 = E(x)]$，那么 $\hat{x}_k$ 的期望值对于所有的 $k$ 而言都等于真实值。因此，式(3.20)的估计被称为无偏估计。注意，这个特性与增益矩阵 $K_k$ 的值无关。这对于估计器来说是一个非常好的特性，因为它说明估计值 $\hat{x}$ 的平均值将会等于真实值 $x$。

#### 最优增益矩阵的求解标准

下面我们把注意力转移到求取 $K_k$ 的最佳值上。因为估计器的无偏性与我们使用的 $K_k$ 取值无关，所以我们需要选择其他标准来决定 $K_k$ 的取值。我们选择的最优标准是使 $k$ 时刻估计误差的方差和最小。

$$
J_k = E[(x_1 - \hat{x}_1)^2] + \cdots + E[(x_n - \hat{x}_n)^2]
$$

$$
= E(\epsilon_{x_1,k}^2 + \cdots + \epsilon_{x_n,k}^2) = E(\epsilon_{x,k}^T \epsilon_{x,k})
$$

$$
= E[\text{Tr}(\epsilon_{x,k} \epsilon_{x,k}^T)] = \text{Tr}(P_k) \quad (3.22)
$$

其中 $P_k$ 为估计误差的协方差矩阵，在上述式中被定义。

#### 估计误差协方差矩阵的递推计算

我们可以用类似式(3.21)的过程来递推的计算 $P_k$，即

$$
P_k = E(\epsilon_{x,k} \epsilon_{x,k}^T)
$$

$$
= E\{[(I - K_kH_k)\epsilon_{x,k-1} - K_kv_k][(I - K_kH_k)\epsilon_{x,k-1} - K_kv_k]^T\}
$$

$$
= (I - K_kH_k)E(\epsilon_{x,k-1}\epsilon_{x,k-1}^T)(I - K_kH_k)^T
$$

$$
- K_kE(v_k\epsilon_{x,k-1}^T)(I - K_kH_k)^T - (I - K_kH_k)E(\epsilon_{x,k-1}v_k^T)K_k^T
$$

$$
+ K_kE(v_kv_k^T)K_k^T \quad (3.23)
$$

注意，$\epsilon_{x,k-1}$（$k-1$ 时刻的估计误差）独立于 $v_k$（$k$ 时刻的测量噪声）。因此

$$
E(v_k\epsilon_{x,k-1}^T) = E(v_k)E(\epsilon_{x,k-1}^T) = 0 \quad (3.24)
$$

上述中所有的期望值都为零。因此式(3.23)变成

$$
P_k = (I - K_kH_k)P_{k-1}(I - K_kH_k)^T + K_kR_kK_k^T \quad (3.25)
$$

其中 $R_k$ 是 $v_k$ 的协方差。这就是最小二乘估计误差的协方差递推计算公式。这和我们直觉是一致的：如果测量噪声增加了（$R_k$ 增加），那么估计值的不确定性也会增加（$P_k$ 增加）。注意，因为 $P_k$ 是一个协方差矩阵，所以它是正定的，并且假设 $P_{k-1}$ 和 $R_k$ 是正定的，则式(3.25)保证了 $P_k$ 是正定的。

#### 最优增益矩阵的推导

现在我们需要找出一个 $K_k$ 的值使式(3.22)中的代价函数尽可能的小。对于任何 $K_k$ 来说，估计误差的均值都是零。所以如果我们选择 $K_k$ 使代价函数（$P_k$ 的迹）最小，那么估计误差不仅为零均值，并且会一直趋于零。

为了找到 $K_k$ 的最佳值，我们首先回顾矩阵求导公式：如果 $B$ 是对称的，那么 $\frac{\partial \text{Tr}(ABA^T)}{\partial A} = 2AB$。利用此式，我们可以通过式(3.22)、式(3.25)得到

$$
\frac{\partial J_k}{\partial K_k} = 2(I - K_k H_k) P_{k-1} (-H_k^T) + 2K_k R_k \quad (3.26)
$$

为了找出一个使 $J_k$ 最小的 $K_k$，我们使上述微分为零，则可以解出 $K_k$ 如下：

$$
K_k R_k = (I - K_k H_k) P_{k-1} H_k^T
$$

$$
K_k (R_k + H_k P_{k-1} H_k^T) = P_{k-1} H_k^T \quad (3.27)
$$

$$
K_k = P_{k-1} H_k^T (H_k P_{k-1} H_k^T + R_k)^{-1}
$$

#### 例

式(3.20)、式(3.25)和式(3.27)构成了递推最小二乘估计。递推最小二乘估计可以总结如下：

**1. 初始化**

$$
\hat{x}_0 = E(x)
$$

$$
P_0 = E[(x - \hat{x}_0)(x - \hat{x}_0)^T] \quad (3.28)
$$

如果在测量值获取之前没有可利用的 $x$ 的信息，那么 $P_0 = \infty I$。如果在测量值获取之前已经很好地获得 $x$ 的信息，那么 $P_0 = 0$。

**2. 递推计算（对于 $k = 1, 2, \cdots$）**

(a) 获取测量值 $y_k$，假设 $y_k$ 通过下式求出

$$
y_k = H_k x + v_k \quad (3.29)
$$

其中，$v_k$ 是均值为零、协方差矩阵为 $R_k$ 的随机变量。进一步假设每一步的测量噪声都是相互独立的，即 $E(v_i v_k^T) = R_k \delta_{k-i}$。这意味着测量噪声是白噪声。

(b) 更新 $x$ 的估计值和估计误差协方差矩阵 $P$ 如下：

$$
K_k = P_{k-1} H_k^T (H_k P_{k-1} H_k^T + R_k)^{-1}
$$

$$
\hat{x}_k = \hat{x}_{k-1} + K_k (y_k - H_k \hat{x}_{k-1})
$$

$$
P_k = (I - K_k H_k) P_{k-1} (I - K_k H_k)^T + K_k R_k K_k^T \quad (3.30)
$$

#### 出现的符号以及公式总结
### 数学符号总结



$$
x
$$
- **含义**：待估计的 $n$ 维状态向量（恒定但未知）

$$
\hat{x}_k
$$
- **含义**：$k$ 时刻对状态 $x$ 的估计值

$$
\hat{x}_0
$$
- **含义**：状态的初始估计值，通常设为 $E(x)$

$$
\epsilon_{x,k} = x - \hat{x}_k
$$
- **含义**：$k$ 时刻的估计误差向量



$$
y_k
$$
- **含义**：$k$ 时刻的 $m$ 维测量值向量

$$
H_k
$$
- **含义**：$k$ 时刻的观测矩阵（$m \times n$），描述状态到测量的映射关系

$$
v_k
$$
- **含义**：$k$ 时刻的测量噪声向量

$$
R_k = E(v_k v_k^T)
$$
- **含义**：测量噪声 $v_k$ 的协方差矩阵



$$
K_k
$$
- **含义**：$k$ 时刻的卡尔曼增益矩阵

$$
P_k = E(\epsilon_{x,k} \epsilon_{x,k}^T)
$$
- **含义**：$k$ 时刻估计误差的协方差矩阵

$$
P_0
$$
- **含义**：初始估计误差的协方差矩阵


$$
J_k = \text{Tr}(P_k)
$$
- **含义**：$k$ 时刻的代价函数，等于估计误差方差之和



#### 系统模型公式

$$
y_k = H_k x + v_k
$$
- **含义**：测量方程，描述测量值与状态的关系

#### 递推估计公式

$$
\hat{x}_k = \hat{x}_{k-1} + K_k (y_k - H_k \hat{x}_{k-1}) \quad (3.20)
$$
- **含义**：状态估计的递推更新公式

$$
y_k - H_k \hat{x}_{k-1}
$$
- **含义**：新息（Innovation）或修正项，表示新测量与预测的差异

#### 无偏性证明公式

$$
E(\epsilon_{x,k}) = (I - K_kH_k)E(\epsilon_{x,k-1}) - K_kE(v_k) \quad (3.21)
$$
- **含义**：估计误差均值的递推关系，用于证明估计的无偏性

#### 协方差递推公式

$$
P_k = (I - K_kH_k)P_{k-1}(I - K_kH_k)^T + K_kR_kK_k^T \quad (3.25)
$$
- **含义**：估计误差协方差矩阵的递推更新公式

#### 最优增益公式

$$
K_k = P_{k-1} H_k^T (H_k P_{k-1} H_k^T + R_k)^{-1} \quad (3.27)
$$
- **含义**：使估计误差方差和最小的最优卡尔曼增益

#### 初始化公式

$$
\hat{x}_0 = E(x)
$$
$$
P_0 = E[(x - \hat{x}_0)(x - \hat{x}_0)^T] \quad (3.28)
$$
- **含义**：滤波器的初始条件设置



#### 增益计算

$$
K_k = P_{k-1} H_k^T (H_k P_{k-1} H_k^T + R_k)^{-1}
$$

#### 状态更新

$$
\hat{x}_k = \hat{x}_{k-1} + K_k (y_k - H_k \hat{x}_{k-1})
$$

#### 协方差更新

$$
P_k = (I - K_k H_k) P_{k-1} (I - K_k H_k)^T + K_k R_k K_k^T \quad (3.30)
$$

### 曲线拟合的递推最小二乘法

#### 问题描述

在递推曲线拟合问题中，我们在每一采样时刻获取一组数据 $(t_k, y_k)$，希望为这些数据拟合一条最佳曲线。拟合的曲线可以是线性、二次、正弦或其他形状。

#### 线性曲线拟合的数学模型

假设我们希望用一些数据点拟合一条直线，线性数据拟合问题可以表示为：

$$
y_k = x_1 + x_2 t_k + v_k
$$

$$
E(v_k^2) = R_k \quad (3.59)
$$

其中：
- $t_k$ 是独立变量（通常是时间）
- $y_k$ 是带有噪声的观测数据
- $x_1$ 和 $x_2$ 是待估计的常数参数（截距和斜率）
- $v_k$ 是测量噪声，方差为 $R_k$

#### 矩阵形式表示

测量矩阵可以写为：

$$
H_k = [1 \quad t_k] \quad (3.60)
$$

因此式(3.59)可以写成标准形式：

$$
y_k = H_k x + v_k \quad (3.61)
$$

其中状态向量 $x = [x_1 \quad x_2]^T$。

#### 递推估计的初始化

递推估计需要初始值：

$$
\hat{x}_0 = E(x)
$$

$$
\left[ \begin{matrix} \hat{x}_{1,0} \\ \hat{x}_{2,0} \end{matrix} \right] = \left[ \begin{matrix} E(x_1) \\ E(x_2) \end{matrix} \right]
$$

估计误差协方差矩阵初始化为：

$$
P_0 = E[(x - \hat{x}_0)(x - \hat{x}_0)^T]
$$

$$
= \left[ \begin{matrix} 
E[(x_1 - \hat{x}_{1,0})^2] & E[(x_1 - \hat{x}_{1,0})(x_2 - \hat{x}_{2,0})] \\ 
E[(x_1 - \hat{x}_{1,0})(x_2 - \hat{x}_{2,0})] & E[(x_2 - \hat{x}_{2,0})^2] 
\end{matrix} \right] \quad (3.62)
$$

#### 递推估计算法

对于 $k = 1, 2, \cdots$，按以下步骤更新估计：

**1. 计算卡尔曼增益**

$$
K_k = P_{k-1}H_k^T(H_kP_{k-1}H_k^T + R_k)^{-1}
$$

**2. 更新状态估计**

$$
\hat{x}_k = \hat{x}_{k-1} + K_k(y_k - H_k\hat{x}_{k-1})
$$

**3. 更新误差协方差矩阵**

$$
P_k = (I - K_kH_k)P_{k-1}(I - K_kH_k)^T + K_kR_kK_k^T \quad (3.63)
$$




- **二次曲线拟合**：$H_k = [1 \quad t_k \quad t_k^2]$，$x = [x_1 \quad x_2 \quad x_3]^T$
- **正弦曲线拟合**：$H_k = [1 \quad \sin(\omega t_k) \quad \cos(\omega t_k)]$
- **多项式拟合**：$H_k = [1 \quad t_k \quad t_k^2 \quad \cdots \quad t_k^n]$


# 时间离散系统
### 线性离散时间系统的统计特性

#### 系统模型

假设有下列线性离散时间系统：

$$
x_k = F_{k-1}x_{k-1} + G_{k-1}u_{k-1} + w_{k-1} \tag{4.1}
$$

其中：
- $x_k$：$k$ 时刻的状态向量
- $F_{k-1}$：状态转移矩阵
- $G_{k-1}$：输入增益矩阵
- $u_{k-1}$：已知的输入向量
- $w_{k-1}$：零均值高斯白噪声，协方差为 $Q_{k-1}$

#### 状态均值的演化

对式(4.1)两边取期望，得到状态均值的递推关系：

$$
\bar{x}_k = E(x_k) = F_{k-1}\bar{x}_{k-1} + G_{k-1}u_{k-1} \tag{4.2}
$$

这表明状态的均值演化完全由确定性部分决定，噪声的零均值特性不影响均值演化。

#### 状态协方差的演化

状态协方差定义为：

$$
P_k = E[(x_k - \bar{x}_k)(x_k - \bar{x}_k)^T]
$$

通过推导可得：

$$
P_k = F_{k-1}P_{k-1}F_{k-1}^T + Q_{k-1} \tag{4.4}
$$

这个方程称为**离散时间 Lyapunov 方程**或 **Stein 方程**。

#### 离散时间 Lyapunov 方程的稳态解

当 $F_k = F$ 和 $Q_k = Q$ 为常数时，考虑稳态方程：

$$
P = FPF^T + Q
$$


1. **解的存在唯一性**：当且仅当对于所有的 $i$ 和 $j$，$\lambda_i(F)\lambda_j(F) \neq 1$ 时，存在唯一的对称解 $P$。

2. **稳定系统的情况**：如果 $F$ 是稳定的（所有特征值幅值小于1），则存在唯一对称解：

$$
P = \sum_{i=0}^{\infty} F^i Q (F^T)^i \tag{4.5}
$$

3. **正定性条件**：
   - 如果 $F$ 稳定且 $Q$ 正定（半正定），则 $P$ 正定（半正定）
   - 如果 $F$ 稳定，$Q$ 半正定，且 $(F,Q^{1/2})$ 可控，则 $P$ 正定

#### 系统解的表达式

系统(4.1)的解析解为：

$$
x_k = F_{k,0}x_0 + \sum_{i=0}^{k-1} (F_{k,i+1}w_i + F_{k,i+1}G_i u_i) \tag{4.6}
$$

其中状态转移矩阵定义为：

$$
F_{k,i} = 
\begin{cases}
F_{k-1}F_{k-2}\cdots F_i & k > i \\
I & k = i \\
0 & k < i
\end{cases} \tag{4.7}
$$

#### 状态的概率分布

由于 $x_k$ 是高斯随机变量的线性组合（$x_0$ 和 $w_i$ 都是高斯的），因此 $x_k$ 也是高斯随机变量：

$$
x_k \sim N(\bar{x}_k, P_k) \tag{4.8}
$$

这意味着 $x_k$ 的统计特性完全由其均值 $\bar{x}_k$ 和协方差 $P_k$ 描述。
