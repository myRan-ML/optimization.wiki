# NumPy: 科学计算的基石库

![NumPy Logo](https://numpy.org/images/logo.svg)  
*Author：myRan | Last updated date：Apri 5,2025 | Version：1.0*

---

## 概述
**NumPy**（Numerical Python）是Python编程语言中用于科学计算的基础库，它提供了高性能的多维数组对象`ndarray`以及相关工具，已成为数据科学、机器学习、工程计算等领域的核心基础设施。截至2023年，超过90%的Python科学计算项目直接或间接依赖NumPy。

---

## 历史背景
- **起源**（1995）：前身为Jim Hugunin开发的Numeric库
- **重构**（2001）：Travis Oliphant创建Numarray项目改进性能
- **统一**（2005）：Numeric与Numarray合并形成现代NumPy
- **现状**：2020年成为首批支持Python 3.9的库之一，持续保持每月数百万次下载量

---

## 核心功能

### 1. 多维数组对象 (`ndarray`)
```python
import numpy as np
arr = np.array([[1,2,3], [4,5,6]])  # 创建2x3矩阵
print(arr.shape)  # 输出: (2, 3) 
print(arr.dtype)  # 输出: int64
```

特性：
- 内存连续存储优化
- 支持自动广播（Broadcasting）
- 矢量化操作避免显式循环
- 数据类型精确控制（包括complex128, float32等）

### 2. 数学运算
```python
a = np.array([1,2,3])
b = np.array([4,5,6])
print(a + b)    # 逐元素加法: [5 7 9]
print(a @ b)    # 点积 `@`: 32
print(np.sin(a))# 三角函数运算
```

### 3. 线性代数(linalg)
可以记作`linear algorithm`
```python
matrix = np.random.rand(3,3)
det = np.linalg.det(matrix)       # 行列式计算
inv = np.linalg.inv(matrix)       # 矩阵求逆
eigvals = np.linalg.eigvals(matrix)  # 特征值计算
```

### 4. 高效索引
```python
data = np.arange(24).reshape(4,6)
print(data[1:3, ::2])  # 切片操作
print(data[data > 10]) # 布尔索引
```
### 5. 文件I/O
```python
np.save('data.npy', arr)         # 二进制存储
np.savetxt('data.csv', arr, delimiter=',')  # 文本存储
```

## 关键技术优势
| 特性             | 传统Python列表          | NumPy数组               |
|------------------|-------------------------|-------------------------|
| **内存效率**     | 每个元素存储对象引用     | 连续内存块存储数据      |
| **执行速度**     | 慢（解释型循环）         | 快（C级优化）           |
| **并行计算支持** | 有限                     | SIMD指令优化            |
| **数据类型一致性** | 不强制                 | 严格类型控制            |
| **维度操作灵活性** | 仅支持一维             | 支持N维                 |
```text
`SIMD` 单指令多数据
``` 

## 主要应用场景
这部分内容参考网上博客，正确性暂时无法验证
### 1. 数据预处理
```python
# 标准化处理
data = np.random.normal(0, 1, 1000)
normalized = (data - np.mean(data)) / np.std(data)
```

### 2. 图像处理
```python
# RGB图像处理 (HxWx3数组)
image = np.random.randint(0,256, (512,512,3), dtype=np.uint8)
gray = np.dot(image[...,:3], [0.2989, 0.5870, 0.1140])
```

### 3. 机器学习
```python
# 实现简单线性回归
X = np.array([...])  # 特征矩阵
y = np.array([...])  # 目标值
theta = np.linalg.inv(X.T @ X) @ X.T @ y
```

### 4. 物理模拟
```python
# 波动方程求解
dx = 0.01; dt = 0.001
u = np.zeros((1000, 1000))  # 二维波动场
u_new = 2*u - u_old + c**2 * dt**2 * laplacian(u)
```

## 生态环境
![Numpy底层](eco_environment.svg)

## 学习资源
- [官方文档](numpy.org/doc)
- 《Python数据科学手册》（Jake VanderPlas著）
- [NumPy教程项目](github.com/numpy/numpy-tutorials)
- [交互式学习](https://learn.datacamp.com/courses/intro-to-python-for-data-science)