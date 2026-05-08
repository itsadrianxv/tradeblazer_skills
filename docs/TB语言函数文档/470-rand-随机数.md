---
title: "Rand-随机数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=470"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "470"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Rand-随机数

### Rand-随机数

```cpp
Numeric Rand(Numeric x,Numeric y)
```

**说明：**

> 返回位于两个指定数之间的一个随机数，每次计算都将返回一个新的数值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 函数Rand将返回的最小值 |
| y      | Numeric | 函数Rand将返回的最大值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 随机数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Rand:" + Text(Rand(1,10)));
    }
```
