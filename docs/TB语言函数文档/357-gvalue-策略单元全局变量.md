---
title: "gvalue-策略单元全局变量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=357"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "357"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# gvalue-策略单元全局变量

### gvalue-策略单元全局变量

**说明：**

> 某个索引的全局变量，暂时只支持存储数值，SetGlobalVar和GetGlobalVar简化版本

**示例：**

```cpp
Events
    OnReady()
    {
        Print("gvalue:" + Text(gvalue[0]));
        If(gvalue[0] == InvalidNumeric())
        {
            gvalue[0] = 1;
        }
        Else
        {
            gvalue[0] = gvalue[0] + 1;
        }
        Print("gvalue:" + Text(gvalue[0]));
    }
```
