---
title: "GetGlobalVar-获取某个索引的全局变量值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=360"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "360"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetGlobalVar-获取某个索引的全局变量值

### GetGlobalVar-获取某个索引的全局变量值

```cpp
Numeric GetGlobalVar(Integer nIndex)
```

**说明：**

> 获取某个索引的全局变量值。暂时只支持存储数字，可自己通过0和1来表示bool型的true和false。配合SetGlobalVar使用。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| nIndex | Integer | 要获取全局变量的索引值，该值从0开始计数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 某个索引的全局变量值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetGlobalVar:" + Text(GetGlobalVar(2)));
        Bool ret = SetGlobalVar(2, 10);
        Print("SetGlobalVar:" + IIFString(ret, "True", "False"));
        Print("GetGlobalVar:" + Text(GetGlobalVar(2)));
    }
```

**输出：**

> GetGlobalVar:N/A<br>
> SetGlobalVar:True<br>
> GetGlobalVar:10
