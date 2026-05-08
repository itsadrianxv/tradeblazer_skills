---
title: "GetGroupName-获取分组名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1026"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1026"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetGroupName-获取分组名称

### GetGroupName-获取分组名称

```cpp
String GetGroupName()
```

**说明：**

> 获取分组名称。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 分组名称 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetGroupName:" + GetGroupName());
    }
```
