---
title: PyTorch 神经网络学习笔记
date: 2026-04-29 05:50:00
categories:
  - 深度学习
tags:
  - PyTorch
  - 神经网络
  - 深度学习
---

# PyTorch 神经网络学习笔记

## 一、基础网络结构解析

### 1.1 版本一：最简单的全连接神经网络（仅定义结构）

```python
import torch
import torch.nn as nn
import torch.optim as optim

# 定义一个简单的全连接神经网络
class SimpleNN(nn.Module):
    def __init__(self):
        super(SimpleNN, self).__init__()
        self.fc1 = nn.Linear(2, 2)  # 输入层到隐藏层
        self.fc2 = nn.Linear(2, 1)   # 隐藏层到输出层

    def forward(self, x):
        x = torch.relu(self.fc1(x))  # ReLU 激活函数
        x = self.fc2(x)
        return x

# 创建网络实例
model = SimpleNN()
print(model)
```

**网络结构：**

```
Input(2) → fc1 → ReLU → fc2 → Output(1)
```

**关键组件说明：**

| 组件 | 说明 |
|------|------|
| `nn.Module` | 所有 PyTorch 模型的基类 |
| `nn.Linear(in, out)` | 全连接层，计算 y = xWᵀ + b |
| `torch.relu()` | 激活函数，负值置为 0 |
| `forward()` | 定义前向传播的计算逻辑 |

---

## 二、完整训练流程

### 2.1 版本二：加入 GPU 支持与完整训练循环

```python
import torch
import torch.nn as nn
import torch.optim as optim

# 1. 定义一个简单的神经网络模型
class SimpleNN(nn.Module):
    def __init__(self):
        super(SimpleNN, self).__init__()
        self.fc1 = nn.Linear(2, 2)  # 输入层到隐藏层
        self.fc2 = nn.Linear(2, 1)  # 隐藏层到输出层

    def forward(self, x):
        x = torch.relu(self.fc1(x))  # ReLU 激活函数
        x = self.fc2(x)
        return x

# 2. 创建模型实例
model = SimpleNN()
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)

# 3. 定义损失函数和优化器
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# 4. 训练数据
X = torch.randn(10, 2, device=device)  # 10 个样本，2 个特征
Y = torch.randn(10, 1, device=device)   # 10 个目标值

# 5. 训练循环
for epoch in range(100):
    optimizer.zero_grad()
    output = model(X)
    loss = criterion(output, Y)
    loss.backward()
    optimizer.step()
    if (epoch + 1) % 10 == 0:
        print(f'Epoch [{epoch + 1}/100], Loss: {loss.item():.4f}')
```

**训练循环的五个核心步骤（顺序不能错）：**

```
① zero_grad() → 清除梯度（防止梯度累积）
② model(X)    → 前向传播，得到预测值
③ criterion() → 计算预测值与真实值的差距
④ backward()  → 反向传播，计算各参数的梯度
⑤ step()      → 根据梯度更新参数
```

### 2.2 GPU 注意事项

```python
# ✅ 正确：数据创建时指定 device
X = torch.randn(10, 2, device=device)

# ❌ 错误：数据在 CPU，模型在 GPU → 运行时报错
X = torch.randn(10, 2)
model.to("cuda")
```

### 2.3 Adam vs SGD 对比

| 对比项 | SGD | Adam |
|--------|-----|------|
| 学习率 | 固定 | 自适应调整 |
| 收敛速度 | 较慢 | 较快 |
| 典型学习率 | 0.01 | 0.001 |
| 适用场景 | 大规模训练调优 | 快速实验、默认首选 |

### 2.4 版本三：加深网络 + 明确任务数据

```python
import torch
import torch.nn as nn
import torch.optim as optim

# 1. 三层网络，输入从 2 扩展到 3
class SimpleNN(nn.Module):
    def __init__(self):
        super(SimpleNN, self).__init__()
        self.fc1 = nn.Linear(3, 2)   # 输入层到隐藏层
        self.fc2 = nn.Linear(2, 2)   # 新增中间层
        self.fc3 = nn.Linear(2, 1)   # 隐藏层到输出层

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = torch.relu(self.fc2(x))
        x = self.fc3(x)
        return x

# 2. 创建模型实例
model = SimpleNN()
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)

# 3. 损失函数和优化器（学习率提高到 0.01）
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.01)

# 4. 明确任务数据：全 1 输入 → 全 0 输出
X = torch.ones(10, 3, device=device)   # 10 个样本，全为 1
Y = torch.zeros(10, 1, device=device)  # 目标全为 0

# 5. 训练循环（每轮都输出）
for epoch in range(100):
    optimizer.zero_grad()
    output = model(X)
    loss = criterion(output, Y)
    loss.backward()
    optimizer.step()
    print(f'Epoch [{epoch + 1}/100], Loss: {loss.item():.4f}')
```

**与版本二的主要区别：**

| 对比项 | 版本二 | 版本三 |
|--------|--------|--------|
| 网络层数 | 2层 (2→2→1) | 3层 (3→2→2→1) |
| 输入特征 | 2 个 | 3 个 |
| 训练数据 | 随机数（不收敛到0） | 全1→全0（可收敛到 0） |
| 学习率 | 0.001 | 0.01 |

**网络结构合理性分析：**

对于"全1→全0"这个极简任务，当前三层网络明显过于复杂：

```python
# 一个线性层完全足够
model = nn.Linear(3, 1)  # 只需学会将权重和偏置趋近于 0
```

更合理的真实任务网络设计应先扩展维度再压缩：

```python
fc1 = nn.Linear(3, 16)   # 先扩展，提取特征
fc2 = nn.Linear(16, 8)   # 逐渐压缩
fc3 = nn.Linear(8, 1)    # 输出
```

---

## 三、层间连接与激活函数原理

### 3.1 全连接层的作用

每个输入特征影响每个输出神经元，保证信息不丢失：

```
x1 ──┬──→ h1
x2 ──┼──→ h1
x3 ──┘
x1 ──┬──→ h2
x2 ──┼──→ h2
x3 ──┘
```

### 3.2 为什么需要激活函数

多层线性层叠加本质上等价于一层线性变换：

```python
# 没有激活函数
y = W2 @ (W1 @ x + b1) + b2
  = (W2@W1) @ x + (W2@b1 + b2)
  = W' @ x + b'  # 等价于一层，多层无意义！

# 加入 ReLU 后，无法再化简，多层才真正有意义
x = relu(W1 @ x + b1)
x = W2 @ x + b2
```

### 3.3 输出层为什么不加激活函数

取决于任务类型：

| 任务类型 | 输出层激活函数 | 原因 |
|----------|---------------|------|
| 回归 | ❌ 无 | 输出值域为 (-∞, +∞)，不应限制范围 |
| 二分类 | Sigmoid | 输出压缩到 (0,1)，表示概率 |
| 多分类 | Softmax | 各类别概率之和为 1 |

---

## 四、常见激活函数

### 4.1 各激活函数对比

| 激活函数 | 输出范围 | 梯度消失 | 神经元死亡 | 计算速度 |
|----------|----------|----------|-----------|----------|
| Sigmoid | (0,1) | ❌ 严重 | — | 慢 |
| Tanh | (-1,1) | ❌ 有 | — | 慢 |
| ReLU | [0,+∞) | ✅ 缓解 | ❌ 有 | 最快 |
| Leaky ReLU | (-∞,+∞) | ✅ 缓解 | ✅ 解决 | 快 |
| GELU | (-∞,+∞) | ✅ 好 | ✅ 解决 | 中 |
| SwiGLU | (-∞,+∞) | ✅ 最好 | ✅ 解决 | 中 |

### 4.2 主流模型使用情况

```
BERT（2018）      →  GELU
GPT-2/3（2019-2020） →  GELU
Vision Transformer →  GELU
LLaMA 1/2/3（Meta） →  SwiGLU
Mistral            →  SwiGLU
Gemma（Google）    →  GELU / SwiGLU
```

### 4.3 选用建议

```python
自己写小网络  →  ReLU，简单够用
NLP / 大模型  →  GELU 或 SwiGLU，效果更好
```

---

## 五、现代复杂神经网络设计思路

### 5.1 主流架构

| 架构 | 适用场景 | 核心思想 |
|------|----------|----------|
| MLP（全连接） | 结构化数据、简单回归 | 本文示例 |
| CNN | 图像、空间数据 | 局部感知 + 权重共享 |
| RNN / LSTM | 时序数据、早期 NLP | 带记忆的循环结构 |
| Transformer | NLP、图像、多模态 | 注意力机制，当前主流 |
| GNN | 图结构数据 | 节点间消息传递 |

### 5.2 三大关键设计思想

**① 残差连接（解决梯度消失）**

```
传统：x → 层 → 层 → 层 → 输出
残差：x → 层 → 层 → (+x) → 输出
               ↑
        跳过连接，梯度可以直接回传
```

**② 注意力机制（Transformer 核心）**

动态分配权重，而非平等对待所有输入：

```
"我今天吃了一个苹果，它很好吃"
         ↑         ↑
"苹果" → "它" 应该关注"苹果"
```

**③ 归一化层（稳定训练）**

```python
x = self.fc(x)
x = self.layer_norm(x)   # 归一化，防止梯度爆炸
x = self.relu(x)
```

### 5.3 GPT 结构示意

```
输入文字
    ↓
Token Embedding   # 文字转向量
    ↓
Position Encoding  # 注入位置信息
    ↓
┌─────────────────┐
│  Transformer    │
│    Block × 96   │  ← GPT-3 叠了 96 层
│                 │
│  ┌───────────┐  │
│  │  注意力层 │  │  # 计算词与词之间的关系
│  └───────────┘  │
│       ↓ (+残差) │
│  ┌───────────┐  │
│  │  MLP 层   │  │  # 特征变换
│  └───────────┘  │
│       ↓ (+残差) │
└─────────────────┘
    ↓
Linear + Softmax  # 预测下一个词的概率
```

### 5.4 实际工程做法

现在很少从零设计，通常在预训练模型上微调：

```python
# 加载预训练模型，只改最后一层
model = torchvision.models.resnet50(pretrained=True)
model.fc = nn.Linear(2048, num_classes)  # 只替换输出层
```

---

## 六、网络优化方向

### 6.1 激活函数替换

```python
# 替换为 GELU
x = torch.nn.functional.gelu(self.fc1(x))

# 或 Leaky ReLU（解决神经元死亡）
self.act = nn.LeakyReLU(0.01)
```

### 6.2 加入正则化

**Dropout（防止过拟合）**

```python
self.dropout = nn.Dropout(p=0.3)

def forward(self, x):
    x = torch.relu(self.fc1(x))
    x = self.dropout(x)  # 激活函数后加
    ...
```

**BatchNorm（稳定训练）**

```python
self.bn1 = nn.BatchNorm1d(2)

def forward(self, x):
    x = torch.relu(self.bn1(self.fc1(x)))  # Linear → BN → 激活
    ...
```

### 6.3 学习率调度

```python
scheduler = torch.optim.lr_scheduler.StepLR(
    optimizer, step_size=30, gamma=0.1  # 每30轮学习率乘以0.1
)

for epoch in range(100):
    ...
    scheduler.step()  # 每轮更新学习率
```

### 6.4 早停与模型保存

```python
best_loss = float('inf')
patience, counter = 10, 0

for epoch in range(100):
    ...
    if loss.item() < best_loss:
        best_loss = loss.item()
        torch.save(model.state_dict(), 'best_model.pth')
        counter = 0
    else:
        counter += 1
        if counter >= patience:
            print(f"早停，最优 Loss: {best_loss:.4f}")
            break
```

### 6.5 优化优先级

```
① 换激活函数（GELU）    → 5 分钟，几乎无副作用
② 加学习率调度器        → 10 分钟，收敛更稳定
③ 加 BatchNorm          → 15 分钟，训练更稳定
④ 加 Dropout            → 15 分钟，数据量小时有用
⑤ 加残差连接 + 扩大网络  → 需要重新设计结构
```

---

## 总结

```
理解基础  →  全连接 + 激活函数 + 损失函数 + 反向传播
小网络优化 →  激活函数 + BatchNorm + Dropout + 学习率调度
大网络设计 →  残差连接 + 注意力机制 + 归一化
工程实践  →  预训练模型 + 微调，不从零设计
```

> 本文的简单网络虽小，但其核心逻辑（前向传播 → 计算损失 → 反向传播 → 更新参数）在所有复杂网络中完全一致，是理解现代深度学习的基础。
