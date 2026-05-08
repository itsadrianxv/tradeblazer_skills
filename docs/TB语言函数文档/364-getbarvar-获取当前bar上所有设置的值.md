---
title: "GetBarVar-获取当前Bar上所有设置的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=364"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "364"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetBarVar-获取当前Bar上所有设置的值

### GetBarVar-获取当前Bar上所有设置的值

```cpp
Bool GetBarVar(MapRef value)
```

**说明：**

> 获取当前Bar上所有设置的值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value | MapRef | 获取到的所有Key-value |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 获取成功返回True，否则返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Bool ret = SetBarVar("b", "10");
        Print("SetBarVar:" + IIFString(ret, "True", "False"));
        ret = SetBarVar("c", "20");
        Print("SetBarVar:" + IIFString(ret, "True", "False"));
        Map<String, String> value;
        ret = GetBarVar(value);
        Print("GetBarVar:" + IIFString(ret, "True", "False") + "," + TextMap(value));
    }
```

**输出：**

> SetBarVar:True<br>
> SetBarVar:True<br>
> GetBarVar:True,{{b:10},{c:20}}
