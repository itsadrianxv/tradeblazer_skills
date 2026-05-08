---
title: "RoundUp-向绝对值增大的方向舍入数字"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=487"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "487"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# RoundUp-向绝对值增大的方向舍入数字

### RoundUp-向绝对值增大的方向舍入数字

```cpp
Numeric RoundUp(Numeric x,Integer y)
```

**说明：**

> 远离零值，向上（绝对值增大的方向）舍入数字。 函数 RoundUp和函数 Round功能相似，不同之处在于函数RoundUp总是向上舍入数字。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 需要向上舍入的任意实数 |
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
        //远离零值，向上（绝对值增大的方向）舍入数字
        Print("RoundUp:" + Text(RoundUp(123.456, 1)));
        Print("RoundUp:" + Text(RoundUp(123.456, 0)));
        Print("RoundUp:" + Text(RoundUp(123.456, -1)));
        Print("RoundUp:" + Text(RoundUp(-123.456, 1)));
        Print("RoundUp:" + Text(RoundUp(-123.456, 0)));
        Print("RoundUp:" + Text(RoundUp(-123.456, -1)));
    }
```

**输出：**

> RoundUp:123.5<br>
> RoundUp:124<br>
> RoundUp:130<br>
> RoundUp:-123.5<br>
> RoundUp:-124<br>
> RoundUp:-130
