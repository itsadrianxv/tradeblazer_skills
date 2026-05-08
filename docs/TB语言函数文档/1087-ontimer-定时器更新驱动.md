---
title: "OnTimer-定时器更新驱动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1087"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1087"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnTimer-定时器更新驱动

### OnTimer-定时器更新驱动 

```cpp
void OnTimer(Integer id,Integer millsecs)
```

**说明：**

> 当定时器更新时驱动。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| id       | Integer | 定时器的编号 |
| millsecs | Integer | 定时间的间隔毫秒值 |

**返回值：** 无

**示例：**

```cpp
Vars
    GloBal Map<Integer, String> timers;

Events
    OnInit()
    {
        Integer id = CreateTimer(2000);
        timers[id] = "2秒间隔";
        
        id = CreateTimer(10000);
        timers[id] = "10秒间隔";
    }
    
    OnTimer(Integer id,Integer millsecs)
    {
        if(timers[id] == "2秒间隔")
        {
            Print("OnTimer:2秒间隔");
        }
        else if(timers[id] == "10秒间隔")
        {
            Print("OnTimer:10秒间隔");
        }
    }
```
