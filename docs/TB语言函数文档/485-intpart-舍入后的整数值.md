---
title: "IntPart-舍入后的整数值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=485"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "485"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IntPart-舍入后的整数值

### IntPart-舍入后的整数值

```cpp
Integer IntPart(Numeric x)
```

**说明：**

> 返回实数舍入后的整数值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 需要进行取整处理的实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 实数舍入后的整数值 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回实数舍入后的整数值
        Print("IntPart:" + Text(IntPart(123.456)));
        Print("IntPart:" + Text(IntPart(0)));
        Print("IntPart:" + Text(IntPart(-123.456)));
    }
```

**输出：**

> IntPart:123<br>
> IntPart:0<br>
> IntPart:-124
