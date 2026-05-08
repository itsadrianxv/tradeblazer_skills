---
title: "FormulaName-获得当前执行的公式名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1031"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1031"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FormulaName-获得当前执行的公式名称

### FormulaName-获得当前执行的公式名称 

```cpp
String FormulaName()
```

**说明：**

> 获得当前执行的公式名称，该函数不能用于用户函数中。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前执行的公式名称 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("FormulaName:" + FormulaName());
    }
```
