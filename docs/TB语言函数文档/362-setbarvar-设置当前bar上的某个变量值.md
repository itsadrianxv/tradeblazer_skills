---
title: "SetBarVar-设置当前Bar上的某个变量值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=362"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "362"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetBarVar-设置当前Bar上的某个变量值

### SetBarVar-设置当前Bar上的某个变量值

```cpp
Bool SetBarVar(String key, String value)
```

**说明：**

> 设置当前Bar上的某个变量值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| key | String | 索引 |
| value | String | 设置值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 设置成功返回True，否则返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Bool ret = SetBarVar("b", "10");
        Print("SetBarVar:" + IIFString(ret, "True", "False"));
        String value;
        ret = GetBarVar("b", value);
        Print("GetBarVar:" + IIFString(ret, "True", "False") + "," + value);
    }
```

**输出：**

> SetBarVar:True<br>
> GetBarVar:True,10
