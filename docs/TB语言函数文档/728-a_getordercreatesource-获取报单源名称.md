---
title: "A_GetOrderCreateSource-获取报单源名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=728"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "728"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetOrderCreateSource-获取报单源名称

### A_GetOrderCreateSource-获取报单源名称

```cpp
String A_GetOrderCreateSource()
```

**说明：**

> 获取报单源名称，组成： 公式名@工作区@组名@单元名。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 报单源名称 |

**示例：**

```cpp
Events
    OnReady()
    {
        //获取报单源名称
        Print("A_GetOrderCreateSource:" + A_GetOrderCreateSource);
    }
```
