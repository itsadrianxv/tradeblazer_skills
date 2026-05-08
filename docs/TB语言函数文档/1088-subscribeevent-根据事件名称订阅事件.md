---
title: "SubscribeEvent-根据事件名称订阅事件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1088"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1088"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SubscribeEvent-根据事件名称订阅事件

### SubscribeEvent-根据事件名称订阅事件 

```cpp
void SubscribeEvent(String name)
void SubscribeEvent(String name, Array<String> keys)
```

**说明：**

> 根据事件名称订阅事件。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String        | 事件名称 |
| keys   | Array&lt;string&gt; | 事件键名列表 |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        SubscribeEvent("系统-选股事件");	//订阅系统选股事件
    }

    OnReady()
    {    
        Map<String,String> mySyms;	//推送自定义合约的MAP
        mySyms["合约集合"]="rb888.SHFE,000001.SZSE";	//选股合约
        mySyms["板块名称"]="测试选股_测试";	//自定义行情设置，格式是：一级板块_二级板块
        mySyms["添加方式"]="append";	//更新方式：override,append
        PublishEvent("系统-选股事件", mySyms, "");	//发布选股事件到行情报价
        Print("PublishEvent:" + mySyms["板块名称"]);
    }
    
    OnEvent(StringRef evtName,MapRef<String,String> evtValue)
    {
        Print("eventName:" + evtName + ",value:" + TextMap(evtValue));
    }
```
