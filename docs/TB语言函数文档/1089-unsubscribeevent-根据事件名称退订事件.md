---
title: "UnsubscribeEvent-根据事件名称退订事件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1089"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1089"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# UnsubscribeEvent-根据事件名称退订事件

### UnsubscribeEvent-根据事件名称退订事件 

```cpp
void UnsubscribeEvent(String name)
```

**说明：**

> 根据事件名称退订事件。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 事件名称 |

**返回值：** 无

**示例：**

```cpp
Vars
    Global Integer count(0);

Events
    OnInit()
    {
        SubscribeEvent("系统-选股事件");//订阅系统选股事件
        Print("SubscribeEvent:系统-选股事件");
        CreateTimer(2000, 0, 10);
    }
    
    OnEvent(StringRef evtName,MapRef<String,String> evtValue)
    {
        Print("eventName:" + evtName + ",value:" + TextMap(evtValue));
    }
    
    OnTimer(Integer id,Integer millsecs)
    {
        Map<String,String> mySyms;//推送自定义合约的MAP
        mySyms["合约集合"]="rb888.SHFE,000001.SZSE";//选股合约
        mySyms["板块名称"]="测试选股_测试2";//自定义行情设置，格式是：一级板块_二级板块
        mySyms["添加方式"]="append";//更新方式：override,append
        PublishEvent("系统-选股事件", mySyms, "");//发布选股事件到行情报价
        Print("PublishEvent:" + mySyms["板块名称"]);
        if(count == 5)
        {
            UnsubscribeEvent("系统-选股事件");
            Print("UnsubscribeEvent:系统-选股事件");
        }
        count = count + 1;
    }
```
