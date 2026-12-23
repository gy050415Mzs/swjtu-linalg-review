# 框框老师第二讲配套习题库：矩阵（6 大题型）

> 按需加载切片。覆盖矩阵乘法/高次幂、初等矩阵左行右列、求逆、伴随矩阵、矩阵方程、矩阵的秩。

### 题型 1：秩 1 矩阵高次幂 $A^n$
- **题目**：设 $A = \begin{pmatrix} 1 \\ -2 \\ 1 \end{pmatrix}\begin{pmatrix} 2 & 1 & -1 \end{pmatrix} = \begin{pmatrix} 2 & 1 & -1 \\ -4 & -2 & 2 \\ 2 & 1 & -1 \end{pmatrix}$，求 $A^{10}$。
- **破题**：$A = \alpha\beta^T$，先算内积 $\beta^T\alpha = \text{tr}(A)$。
- **板书**：$\beta^T\alpha = 2 - 2 - 1 = -1$，故 $A^{10} = (-1)^9 A = -A = \begin{pmatrix} -2 & -1 & 1 \\ 4 & 2 & -2 \\ -2 & -1 & 1 \end{pmatrix}$。

### 题型 2：初等变换与初等矩阵（“左行右列”）
- **题目**：设 3 阶阵 $A$ 先交换第 1、3 行，再把第 2 行的 3 倍加到第 1 行得到 $B$，求满足 $PA=B$ 的 $P$。
- **破题**：全是行变换 $\Rightarrow$ 对单位阵 $E$ 做完全相同顺序的行变换即得 $P$。
- **板书**：
  $E = \begin{pmatrix} 1&0&0\\0&1&0\\0&0&1 \end{pmatrix} \xrightarrow{r_1 \leftrightarrow r_3} \begin{pmatrix} 0&0&1\\0&1&0\\1&0&0 \end{pmatrix} \xrightarrow{r_1+3r_2} \begin{pmatrix} 0&3&1\\0&1&0\\1&0&0 \end{pmatrix} = P$。

### 题型 3：初等行变换求逆矩阵 $A^{-1}$
- **题目**：求 $A = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 2 & 1 \\ 3 & 4 & 3 \end{pmatrix}$ 的逆矩阵。
- **破题**：拼 $(A \mid E)$ 只作初等行变换化为 $(E \mid A^{-1})$。
- **板书**：
  $\left(\begin{array}{ccc|ccc} 1&2&3&1&0&0\\2&2&1&0&1&0\\3&4&3&0&0&1 \end{array}\right) \xrightarrow{r} \left(\begin{array}{ccc|ccc} 1&0&0&1&3&-2\\0&1&0&-3/2&-3&5/2\\0&0&1&1&1&-1 \end{array}\right)$，故 $A^{-1} = \begin{pmatrix} 1&3&-2\\-3/2&-3&5/2\\1&1&-1 \end{pmatrix}$。

### 题型 4：伴随矩阵 $A^*$ 综合计算
- **题目**：设 3 阶阵 $A$ 满足 $|A|=2$，求 $|(2A)^{-1} - A^*|$。
- **破题**：利用 $A^* = |A|A^{-1} = 2A^{-1}$ 把 $A^*$ 统一化成 $A^{-1}$。
- **板书**：
  原式 $= |\frac{1}{2}A^{-1} - 2A^{-1}| = |-\frac{3}{2}A^{-1}| = \left(-\frac{3}{2}\right)^3 |A|^{-1} = -\frac{27}{8}\times\frac{1}{2} = -\frac{27}{16}$。
- **避坑**：提系数 $-\frac{3}{2}$ 出 3 阶行列式必须加 $3$ 次方！

### 题型 5：矩阵方程 $AX = B$
- **题目**：解矩阵方程 $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} X = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$。
- **破题**：左乘用行变换，拼 $(A \mid B) \xrightarrow{r} (E \mid X)$（或 2 阶直接口诀求 $A^{-1}$）。
- **板书**：$|A| = -2$，$A^{-1} = -\frac{1}{2}\begin{pmatrix} 4&-2\\-3&1 \end{pmatrix}$，故 $X = A^{-1}B = -\frac{1}{2}\begin{pmatrix} 0&-2\\-1&1 \end{pmatrix} = \begin{pmatrix} 0&1\\1/2&-1/2 \end{pmatrix}$。

### 题型 6：矩阵的秩与 $AB=O$
- **题目**：设 $A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & t & 2 \\ 1 & 3 & 2 \end{pmatrix}$，$B$ 为 3 阶非零矩阵且 $AB=O$，求 $t$。
- **破题**：$AB=O$ 且 $B\neq O \Rightarrow R(A) \le 3 - R(B) \le 2 \Rightarrow |A|=0$。
- **板书**：
  $|A| = \begin{vmatrix} 1&2&1\\0&t-4&0\\0&1&1 \end{vmatrix} = t-4 = 0 \Rightarrow t=4$。
