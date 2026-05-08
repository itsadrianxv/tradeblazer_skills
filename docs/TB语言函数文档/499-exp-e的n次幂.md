---
title: "Exp-e的N次幂"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=499"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "499"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Exp-e的N次幂

### Exp-e的N次幂

```cpp
Numeric Exp(Numeric x)
```

**说明：**

> 返回e的x次幂。常数 e 等于 2.71828182845904，是自然对数的底数。<br>
> 如果要计算以其他常数为底的幂，请用指数操作符（^）。<br>
> Exp函数是计算自然对数的 Ln 函数的反函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 为底数e的指数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | e的x次幂 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回e的Number次幂
        Print("Exp:" + Text(Exp(2)));
        Print("Exp:" + Text(Exp(1)));
        Print("Exp:" + Text(Exp(0.5)));
        Print("Exp:" + Text(Exp(0)));
        Print("Exp:" + Text(Exp(-2)));
    }
```

**输出：**

> Exp:7.389056<br>
> Exp:2.718282<br>
> Exp:1.648721<br>
> Exp:1<br>
> Exp:0.135335
