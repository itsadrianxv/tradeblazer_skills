---
title: "Tanh-双曲正切值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=482"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "482"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Tanh-双曲正切值

### Tanh-双曲正切值

```cpp
Numeric Tanh(Numeric x)
```

**说明：**

> 返回某一数字的双曲正切值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 任意实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 双曲正切值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Tanh:" + Text(Tanh(2)));
    }
```

**输出：**

> Tanh:0.964028
