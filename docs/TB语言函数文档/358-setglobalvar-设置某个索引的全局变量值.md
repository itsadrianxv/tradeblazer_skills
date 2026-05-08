---
title: "SetGlobalVar-设置某个索引的全局变量值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=358"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "358"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetGlobalVar-设置某个索引的全局变量值

### SetGlobalVar-设置某个索引的全局变量值

```
Bool SetGlobalVar(Integer nIndex,Numeric dVal)
```

**说明：**

> 设置某个索引的全局变量值。暂时只支持存储数字，可自己通过0和1来表示bool型的true和false。配合GetGlobalVar使用。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| nIndex | Integer | 要设置全局变量的索引值，该值从0开始计数 |
| dVal   | Numeric | 要设置变量的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 设置成功返回True，否则返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Bool ret = SetGlobalVar(2, 10);
        Print("SetGlobalVar:" + IIFString(ret, "True", "False"));
        Print("GetGlobalVar:" + Text(GetGlobalVar(2)));
    }
```

**输出：**

> SetGlobalVar:True<br>
> GetGlobalVar:10
