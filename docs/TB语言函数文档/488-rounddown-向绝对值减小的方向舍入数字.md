---
title: "RoundDown-向绝对值减小的方向舍入数字"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=488"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "488"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# RoundDown-向绝对值减小的方向舍入数字

### RoundDown-向绝对值减小的方向舍入数字

```cpp
Numeric RoundDown(Numeric x,Integer y)
```

**说明：**

> 靠近零值，向下（绝对值减小的方向）舍入数字。 函数 RoundDown和函数 Round功能相似，不同之处在于函数RoundDown总是向下舍入数字。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 需要向下舍入的任意实数 |
| y      | Integer | 舍入后的数字的位数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 舍入后的数字 |

**示例：**

```cpp
Events
    OnInit()
    {
        //靠近零值，向下（绝对值减小的方向）舍入数字
        Print("RoundDown:" + Text(RoundDown(123.456, 1)));
        Print("RoundDown:" + Text(RoundDown(123.456, 0)));
        Print("RoundDown:" + Text(RoundDown(123.456, -1)));
        Print("RoundDown:" + Text(RoundDown(-123.456, 1)));
        Print("RoundDown:" + Text(RoundDown(-123.456, 0)));
        Print("RoundDown:" + Text(RoundDown(-123.456, -1)));
    }
```

**输出：**

> RoundDown:123.4<br>
> RoundDown:123<br>
> RoundDown:120<br>
> RoundDown:-123.4<br>
> RoundDown:-123<br>
> RoundDown:-120
