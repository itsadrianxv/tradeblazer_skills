---
title: "Norms-正态分布概率密度函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=560"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "560"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Norms-正态分布概率密度函数

### Norms-正态分布概率密度函数

```cpp
Numeric Norms(Numeric price = 0.1)
```

**说明：**

> 正态分布概率密度函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| price | Numeric | 数值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 正态分布概率密度函数值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Norms:" + Text(Norms(-0.3)));//正态分布概率密度函数
    }
```

**输出：**

> Norms:0.381388
