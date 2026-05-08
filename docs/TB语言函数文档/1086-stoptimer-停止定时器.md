---
title: "StopTimer-停止定时器"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1086"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1086"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StopTimer-停止定时器

### StopTimer-停止定时器

```cpp
Bool StopTimer(Integer timeId)
```

**说明：**

> 停止定时器。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| timeId | Integer | 定时器id |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 停止成功返回True，失败返回False |

**示例：**

```cpp
Vars
    Global Integer id(0);
    Global Integer count(0);

Events
    OnInit()
    {
        id = CreateTimer(2000);
        Print("CreateTimer:" + Text(id));
    }
    
    OnTimer(Integer id,Integer millsecs)
    {
        Print("OnTimer:" + Text(id) + "," + Text(millsecs));
        count = count + 1;
        if(count == 10)
        {
            Bool ret = StopTimer(id);
            Print("StopTimer:" + IIFString(ret, "True", "False"));
        }
    }
    
```
