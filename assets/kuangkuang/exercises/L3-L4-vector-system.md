# 框框老师第三、四讲配套习题库：向量组与线性方程组（6 大题型）

> 按需加载切片。覆盖向量相关性、极大无关组与线性表出、向量组等价、齐次/非齐次通解、含参讨论。

## 第三讲：向量组（3 题型）

### 题型 1：抽象向量组相关性（过渡矩阵法）
- **题目**：已知 $\alpha_1,\alpha_2,\alpha_3$ 线性无关，判断 $\beta_1=\alpha_1+\alpha_2,\; \beta_2=\alpha_2+\alpha_3,\; \beta_3=\alpha_3+\alpha_1$ 是否线性无关。
- **板书**：$(\beta_1,\beta_2,\beta_3) = (\alpha_1,\alpha_2,\alpha_3)\begin{pmatrix} 1&0&1\\1&1&0\\0&1&1 \end{pmatrix}$。算 $|K| = 1(1-0)+1(1-0) = 2 \neq 0 \Rightarrow K$ 可逆 $\Rightarrow$ 线性无关。

### 题型 2：求极大无关组并用其线性表出其余向量（“一锅端”）
- **题目**：设 $\alpha_1=(1,1,2)^T,\; \alpha_2=(2,3,5)^T,\; \alpha_3=(1,2,3)^T,\; \alpha_4=(3,4,7)^T$，求极大无关组并表出其余向量。
- **板书**：
  $A = \begin{pmatrix} 1&2&1&3\\1&3&2&4\\2&5&3&7 \end{pmatrix} \xrightarrow{r_2-r_1,\; r_3-2r_1} \begin{pmatrix} 1&2&1&3\\0&1&1&1\\0&1&1&1 \end{pmatrix} \xrightarrow{r_3-r_2,\; r_1-2r_2} \begin{pmatrix} 1&0&-1&1\\0&1&1&1\\0&0&0&0 \end{pmatrix}$。
  - 秩为 $2$，主元在第 1、2 列，故极大无关组为 $\alpha_1,\alpha_2$；
  - 直接抄非主元列系数：$\alpha_3 = -\alpha_1 + \alpha_2$，$\alpha_4 = \alpha_1 + \alpha_2$。

### 题型 3：向量组等价证明
- **题目**：证明 $\alpha_1,\alpha_2,\alpha_3$ 与 $\beta_1=\alpha_1+\alpha_2,\; \beta_2=\alpha_2+\alpha_3,\; \beta_3=\alpha_1+\alpha_2+2\alpha_3$ 等价。
- **板书**：$(\beta_1,\beta_2,\beta_3)=(\alpha_1,\alpha_2,\alpha_3)T$，$T=\begin{pmatrix} 1&0&1\\1&1&1\\0&1&2 \end{pmatrix}$，$|T|=1(2-1)+1(1-0)=2\neq 0 \Rightarrow T$ 可逆 $\Rightarrow$ 两组等价。

---

## 第四讲：线性方程组（3 题型）

### 题型 4：齐次线性方程组通解 $Ax=0$
- **题目**：求 $\begin{cases} x_1 + 2x_2 - x_3 + x_4 = 0 \\ 2x_1 + 4x_2 - x_3 + 3x_4 = 0 \end{cases}$ 的基础解系与通解。
- **板书**：
  $A = \begin{pmatrix} 1&2&-1&1\\2&4&-1&3 \end{pmatrix} \xrightarrow{r_2-2r_1} \begin{pmatrix} 1&2&-1&1\\0&0&1&1 \end{pmatrix} \xrightarrow{r_1+r_2} \begin{pmatrix} 1&2&0&2\\0&0&1&1 \end{pmatrix}$。
  主元列 $x_1, x_3$；自由未知量 $x_2, x_4$。分别令 $(x_2,x_4)=(1,0)$ 和 $(0,1)$：
  $\xi_1 = (-2,1,0,0)^T,\; \xi_2 = (-2,0,-1,1)^T$，通解 $x = k_1\xi_1 + k_2\xi_2$。

### 题型 5：非齐次线性方程组通解 $Ax=b$
- **题目**：已知 $Ax=b$ 增广矩阵行最简形为 $\left(\begin{array}{cccc|c} 1&0&2&-1&3 \\ 0&1&-1&2&-1 \\ 0&0&0&0&0 \end{array}\right)$，求通解。
- **板书**：
  - 令自由未知量 $x_3=x_4=0$，得特解 $\eta^* = (3, -1, 0, 0)^T$；
  - 齐次部分令 $(x_3,x_4)=(1,0),(0,1)$ 得 $\xi_1=(-2,1,1,0)^T,\; \xi_2=(1,-2,0,1)^T$；
  - 通解：$x = (3,-1,0,0)^T + k_1(-2,1,1,0)^T + k_2(1,-2,0,1)^T$。

### 题型 6：含参方程组讨论
- **题目**：讨论 $a$ 取何值时，$\begin{cases} x_1 + x_2 + x_3 = 1 \\ x_1 + ax_2 + x_3 = a \\ x_1 + x_2 + ax_3 = a^2 \end{cases}$ 无解、唯一解、无穷多解。
- **板书**：
  $(A|b) \xrightarrow{r_2-r_1,\; r_3-r_1} \left(\begin{array}{ccc|c} 1&1&1&1\\0&a-1&0&a-1\\0&0&a-1&(a-1)(a+1) \end{array}\right)$。
  - 当 $a\neq 1$ 时，$R(A)=R(A|b)=3$，唯一解 $x=(-a-1, 1, a+1)^T$；
  - 当 $a=1$ 时，$R(A)=R(A|b)=1<3$，无穷多解 $x=(1,0,0)^T + k_1(-1,1,0)^T + k_2(-1,0,1)^T$。
