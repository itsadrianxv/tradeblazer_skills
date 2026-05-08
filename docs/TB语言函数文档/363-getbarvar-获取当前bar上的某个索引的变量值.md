---
title: "GetBarVar-获取当前Bar上的某个索引的变量值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=363"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "363"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetBarVar-获取当前Bar上的某个索引的变量值

### GetBarVar-获取当前Bar上的某个索引的变量值

```cpp
Bool GetBarVar(String key, StringRef value)
```

**说明：**

> 获取当前Bar上的某个索引的变量值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| key | String | 索引 |
| value | String | 获取到的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 获取成功返回True，否则返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        String value;
        Bool ret = GetBarVar("b", value);
        Print("GetBarVar:" + IIFString(ret, "True", "False") + "," + value);
        ret = SetBarVar("b", "10");
        Print("SetBarVar:" + IIFString(ret, "True", "False"));
        ret = GetBarVar("b", value);
        Print("GetBarVar:" + IIFString(ret, "True", "False") + "," + value);
    }
```

**输出：**

> GetBarVar:False,<br>
> SetBarVar:True<br>
> GetBarVar:True,10
