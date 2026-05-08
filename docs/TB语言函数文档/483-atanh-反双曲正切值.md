---
title: "Atanh-反双曲正切值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=483"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "483"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Atanh-反双曲正切值

### Atanh-反双曲正切值

```cpp
Numeric Atanh(Numeric x)
```

**说明：**

> 返回参数的反双曲正切值，参数必须在 -1～1 之间（除去 -1 和 1）。<br>
> 反双曲正切值的双曲正切即为该函数的参数值，因此 Atanh (Tanh(x)) 等于 x。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | -1～1 之间的任意实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 反双曲正切值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Atanh:" + Text(Atanh(0.5)));
    }
```

**输出：**

> Atanh:0.549306
