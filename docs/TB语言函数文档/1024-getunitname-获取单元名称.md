---
title: "GetUnitName-获取单元名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1024"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1024"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetUnitName-获取单元名称

### GetUnitName-获取单元名称 

```cpp
String GetUnitName()
```

**说明：**

> 获取单元名称。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 单元名称 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetUnitName:" + GetUnitName());
    }
```
