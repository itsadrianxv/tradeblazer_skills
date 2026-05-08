---
title: "Sqrt-正平方根"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=498"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "498"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Sqrt-正平方根

### Sqrt-正平方根

```cpp
Numeric Sqrt(Numeric x)
```

**说明：**

> 返回参数的正平方根。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 需要求平方根的数字，如果该数字为负，则函数Sqrt返回无效值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 参数的正平方根 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回参数的正平方根
        Print("Sqrt:" + Text(Sqrt(2)));
        Print("Sqrt:" + Text(Sqrt(-2)));//负数的平方根无实数解
    }
```

**输出：**

> Sqrt:1.414214<br>
> Sqrt:N/A
