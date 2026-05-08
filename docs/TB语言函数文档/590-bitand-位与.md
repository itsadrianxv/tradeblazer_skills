---
title: "BitAnd-位与"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=590"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "590"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BitAnd-位与

### BitAnd-位与

```cpp
Integer BitAnd(Integer BitOne, Integer BitTwo)
```

**说明：**

> 位与操作。

**参数：**

| 参数名 | 类型    | 说明               |
| ------ | ------- | ------------------ |
| BitOne | Integer | 原始位数据集合     |
| BitTwo | Integer | 待位与操作的位标识 |

**返回值：**

| 类型    | 说明                   |
| ------- | ---------------------- |
| Integer | 返回位与操作后的位集合 |

**示例：**

```cpp
Events
    OnInit()
    {
        Integer i = 3;
        Integer j = 5;
        Integer num = BitAnd(i, j);
        Print("BitAnd:" + Text(num));
    }
```

**输出：**

> BitAnd:1
