---
title: "Sign-数值符号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=593"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "593"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Sign-数值符号

### Sign-数值符号

```cpp
Integer Sign(Numeric Number)
```

**说明：**

> 返回数字的符号。

**参数：**

| 参数名 | 类型    | 说明     |
| ------ | ------- | -------- |
| Number | Numeric | 任意实数 |

**返回值：**

| 类型    | 说明                                                         |
| ------- | ------------------------------------------------------------ |
| Integer | 返回数字的符号。当数字为正数时返回 1，为零时返回 0，为负数时返回 -1 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回数字的符号
        Print("Sign:" + Text(Sign(2)));
        Print("Sign:" + Text(Sign(1)));
        Print("Sign:" + Text(Sign(0)));
        Print("Sign:" + Text(Sign(-1)));
        Print("Sign:" + Text(Sign(-2)));
    }
```

**输出：**

> Sign:1<br>
> Sign:1<br>
> Sign:0<br>
> Sign:-1<br>
> Sign:-1
