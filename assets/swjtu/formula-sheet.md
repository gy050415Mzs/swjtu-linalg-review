# 西南交大《线性代数公式大全》精编资产库

> 来源：交大印务复习资料第 45–50 页《线性代数公式大全——最新修订》。

## 1. 行列式
- **代数余子式性质**：
  - 某行（列）元素乘**本行（列）**代数余子式之和 $= |D|$；
  - 某行（列）元素乘**另一行（列）**代数余子式之和 $= 0$。
- **翻转与旋转**：$n$ 阶行列式上下/左右翻转、或顺/逆时针转 $90^\circ$，均乘 $(-1)^{\frac{n(n-1)}{2}}$；主/副对角线翻转值不变。
- **拉普拉斯展开**：$\begin{vmatrix}A&O\\C&B\end{vmatrix} = \begin{vmatrix}A&C\\O&B\end{vmatrix} = |A||B|$；副对角 $\begin{vmatrix}O&A\\B&O\end{vmatrix} = (-1)^{mn}|A||B|$（$A$ 为 $m$ 阶，$B$ 为 $n$ 阶）。
- **范德蒙德**：$\prod_{1\le j < i \le n} (x_i - x_j)$。
- **证 $|A|=0$ 的 5 条路径**：① $|A|=-|A|$；② 反证；③ 构造 $Ax=0$ 有非零解；④ $R(A)<n$；⑤ $0$ 是其特征值。

## 2. 矩阵与伴随矩阵
- **可逆等价条件（11 条核心链）**：$|A|\neq 0 \Leftrightarrow R(A)=n \Leftrightarrow$ 行/列向量组无关 $\Leftrightarrow Ax=0$ 只有零解 $\Leftrightarrow Ax=b$ 唯一解 $\Leftrightarrow A\sim E \Leftrightarrow A$ 为初等矩阵乘积 $\Leftrightarrow$ 特征值全不为 $0 \Leftrightarrow A^TA$ 正定。
- **分块矩阵求逆**：
  - $\begin{pmatrix}A&O\\O&B\end{pmatrix}^{-1} = \begin{pmatrix}A^{-1}&O\\O&B^{-1}\end{pmatrix}$；$\begin{pmatrix}O&A\\B&O\end{pmatrix}^{-1} = \begin{pmatrix}O&B^{-1}\\A^{-1}&O\end{pmatrix}$。
- **三大特殊矩阵求高次幂 $A^n$**：
  1. **秩 1 矩阵**：分解 $A = \alpha \beta^T$，则 $A^n = (\beta^T\alpha)^{n-1}A = (\text{tr}(A))^{n-1}A$。
  2. **上三角加单位阵**：$A = E + B$（$B$ 幂零），用二项展开 $(E+B)^n$。
  3. **可对角化阵**：$A = P\Lambda P^{-1} \Rightarrow A^n = P\Lambda^n P^{-1}$。
- **伴随矩阵铁律**：
  - $AA^* = A^*A = |A|E$；$|A^*| = |A|^{n-1}$；$A^* = |A|A^{-1}$；
  - $R(A^*) = \begin{cases} n, & R(A)=n \\ 1, & R(A)=n-1 \\ 0, & R(A)<n-1 \end{cases}$；
  - 特征值：若 $Ax=\lambda x$，则 $A^*x = \frac{|A|}{\lambda}x$（$\lambda\neq 0$）。

## 3. 初等变换、秩与线性方程组
- **初等矩阵**：左行右列；$E(i,j)^{-1}=E(i,j)$，$E(i(k))^{-1}=E(i(\frac{1}{k}))$，$E(ij(k))^{-1}=E(ij(-k))$。
- **秩核心不等式**：
  - $\max(R(A),R(B)) \le R(A,B) \le R(A)+R(B)$；
  - $R(AB) \le \min(R(A),R(B))$；
  - $AB=O \Rightarrow B$ 的列向量是 $Ax=0$ 的解，且 $R(A)+R(B)\le n$；
  - 西尔维斯特不等式：$R(AB) \ge R(A)+R(B)-n$。
- **方程组解的结构**：
  - $R(A)=R(A,b)=n$ 唯一解；$R(A)=R(A,b)<n$ 无穷多解（基础解系含 $n-R(A)$ 个向量）；$R(A)<R(A,b)$ 无解。
  - 若 $\eta^*$ 为特解，$\xi_1,\dots,\xi_{n-r}$ 为基础解系，则 $\eta^*, \xi_1,\dots,\xi_{n-r}$ 线性无关。

## 4. 向量组相关性
- 线性相关 $\Leftrightarrow Ax=0$ 有非零解 $\Leftrightarrow R(A) < s$（向量个数）。
- 线性表出 $\Leftrightarrow Ax=b$ 有解 $\Leftrightarrow R(A)=R(A,b)$。
- 向量组等价 $\Leftrightarrow R(A)=R(B)=R(A,B)$。
- 过渡矩阵判定：$(B)=(A)K$，若 $A$ 无关，则 $B$ 无关 $\Leftrightarrow R(K)=s$（方阵时即 $|K|\neq 0$）。

## 5. 相似矩阵与二次型
- **正交阵**：$A^TA=E \Leftrightarrow A^{-1}=A^T$，列（行）向量为单位正交向量组，$|A|=\pm 1$。
- **施密特正交化**：$\eta_1=\xi_1,\; \eta_2=\xi_2-\frac{(\xi_2,\eta_1)}{(\eta_1,\eta_1)}\eta_1$。
- **等价 / 合同 / 相似**：相似 $\Rightarrow$ 合同（实对称）$\Rightarrow$ 等价（仅对一般阵成立前推后不成立，注意：相似必等价，合同必等价，相似不一定合同，合同不一定相似）。
- **正定二次型充要条件**：正惯性指数 $=n \Leftrightarrow$ 与 $E$ 合同 $\Leftrightarrow$ 特征值全 $>0 \Leftrightarrow$ 各阶顺序主子式全 $>0$（必要条件：$a_{ii}>0, |A|>0$）。
