---
title: "GetWorkspaceName-获取工作区名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1025"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1025"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetWorkspaceName-获取工作区名称

### GetWorkspaceName-获取工作区名称 

```cpp
String GetWorkspaceName()
```

**说明：**

> 获取工作区名称。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 工作区名称 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetWorkspaceName:" + GetWorkspaceName());
    }
```
