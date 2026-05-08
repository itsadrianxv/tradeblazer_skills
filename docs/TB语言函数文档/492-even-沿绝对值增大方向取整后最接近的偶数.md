---
title: "Even-沿绝对值增大方向取整后最接近的偶数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=492"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "492"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Even-沿绝对值增大方向取整后最接近的偶数

### Even-沿绝对值增大方向取整后最接近的偶数

```cpp
Integer Even(Numeric x)
```

**说明：**

> 返回沿绝对值增大方向取整后最接近的偶数。使用该函数可以处理那些成对出现的对象。 如果x为非数值参数，则 Even返回无效值。<br>
> 不论x的正负号如何，函数都向远离零的方向舍入，如果x恰好是偶数，则无需进行任何舍入处理。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 要舍入求偶数的数值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 取整后最接近的偶数 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回沿绝对值增大方向取整后最接近的偶数
        Print("Even:" + Text(Even(123.456)));
        Print("Even:" + Text(Even(0.1)));
        Print("Even:" + Text(Even(0)));
        Print("Even:" + Text(Even(-0.1)));
        Print("Even:" + Text(Even(-123.456)));
    }
```

**输出：**

> Even:124<br>
> Even:2<br>
> Even:0<br>
> Even:-2<br>
> Even:-124
