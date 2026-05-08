---
title: "GetFormulaNames-获取已加载公式的名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1032"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1032"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetFormulaNames-获取已加载公式的名称

### GetFormulaNames-获取已加载公式的名称

```cpp
void GetFormulaNames(ArrayRef<String> names)
```

**说明：**

> 获取已加载公式的名称。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| names  | ArrayRef&lt;string&gt; | 公式名称集合 |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> names;
        GetFormulaNames(names);
        Print("GetFormulaNames:" + TextArray(names));
    }
```
