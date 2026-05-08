---
title: "BitHas-位判断"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=592"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "592"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BitHas-位判断

### BitHas-位判断

```cpp
Bool BitHas(Integer BitSrc,Integer Flag)
```

**说明：**

> 位操作，判断Flag在BitSrc中是否存在。BitHas、DataFlag和Enum_Data系列枚举值，一起使用。 

**参数：**

| 参数名 | 类型    | 说明             |
| ------ | ------- | ---------------- |
| BitSrc | Integer | 原始位数据集合   |
| Flag   | Integer | 待位判断的位标识 |

**返回值：**

| 类型 | 说明                                    |
| ---- | --------------------------------------- |
| Bool | 返回判断结果，存在为true，不存在为false |

**示例：**

```cpp
Events
    OnInit()
    {
        Bool ret = BitHas(DataFlag, Enum_Data_RolloverBackWard);
        Print("BitHas:" + IIFString(ret, "True", "False"));
    }
```
