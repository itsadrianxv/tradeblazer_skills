---
title: "UnsubscribeBar-取消订阅bar行情"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1073"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1073"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# UnsubscribeBar-取消订阅bar行情

### UnsubscribeBar-取消订阅bar行情 

```cpp
Bool UnsubscribeBar(Integer layerId)
```

**说明：**

> 取消订阅bar行情，如果是在非OnInit事件调用，增加或减少数据源，会重运行，相当于多调用ReRun。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| layerId | Integer | 数据源id |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 取消成功返回True，失败返回False |

**示例：**

```cpp
Vars
    Global Integer layerId(0);
    Global Integer count(0);

Events
    OnInit()
    {
        layerId = SubscribeBar(Symbol,Frequency,BeginDateTime,0,Enum_Data_RolloverBackWard);
        CreateTimer(2000);
    }
        
    OnTimer(Integer id,Integer millsecs)
    {
        count = count+1;
        Print("OnTimer count:" + Text(count));
        if(count == 10) 
        { 
            Bool ret = UnsubscribeBar(layerId);
            Print("UnsubscribeBar:" + IIFString(ret,"True","False"));
            StopTimer(id);
        }
    }
```
