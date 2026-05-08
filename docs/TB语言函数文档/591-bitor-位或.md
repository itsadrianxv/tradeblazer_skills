---
title: "BitOr-位或"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=591"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "591"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BitOr-位或

### BitOr-位或

```cpp
Integer BitOr(Integer BitOne, Integer BitTwo)
```

**说明：**

> 位或操作。

**参数：**

| 参数名 | 类型    | 说明               |
| ------ | ------- | ------------------ |
| BitOne | Integer | 原始位数据集合     |
| BitTwo | Integer | 待位或操作的位标识 |

**返回值：**

| 类型    | 说明                   |
| ------- | ---------------------- |
| Integer | 返回位或操作后的位集合 |

**示例：**

```cpp
Events
    OnInit()
    {
        Integer i = 3;
        Integer j = 5;
        Integer num = BitOr(i, j);
        Print("BitOr:" + Text(num));
    }
```

**输出：**

> BitOr:7
