---
title: "MakeDate-将参数生成日期值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=614"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "614"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MakeDate-将参数生成日期值

### MakeDate-将参数生成日期值

```cpp
Integer MakeDate(Integer y,Integer m,Integer d)
```

**说明：**

> 将参数生成日期值。如果参数值无效，自动转化为最小的有效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| y      | Integer | 年信息，为1900-9999的整数 |
| m      | Integer | 月信息，为1-12的整数 |
| d      | Integer | 日信息，为1-31的整数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 生成的日期值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("MakeDate:" + Text(MakeDate(2021, 1, 25)));
        Print("MakeDate:" + Text(MakeDate(343, 23, 25)));
    }
```

**输出：**

> MakeDate:20210125<br>
> MakeDate:19000101
