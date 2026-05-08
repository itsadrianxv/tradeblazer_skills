---
title: "CreateTimer-创建Timer"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1085"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1085"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CreateTimer-创建Timer

### CreateTimer-创建Timer 

```cpp
Integer CreateTimer(Integer intervalMillSecs, TimeStamp beginTime=0,Integer triggerCount=-1)
```

**说明：**

> 创建Timer定时器。<br>
> v1.3.3.0版本修改。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| intervalMillSecs | Integer | 时间间隔，单位毫秒 |
| beginTime        | TimeStamp | 开始<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a>，默认当前时间 |
| triggerCount     | Integer | 触发次数，默认无限次 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 定时器的编号，如果>=0表示成功，否则表示失败 |

**示例：**

```cpp
Vars
    Global Integer id(0);

Events
    OnInit()
    {
        id = CreateTimer(2000, DateTimeAdd(SystemDateTime, 10), 10);
        Print("CreateTimer:" + Text(id));
    }
    
    OnTimer(Integer id,Integer millsecs)
    {
        Print("OnTimer:" + Text(id) + "," + Text(millsecs));
    }
```
