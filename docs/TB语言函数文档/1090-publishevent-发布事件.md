---
title: "PublishEvent-发布事件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1090"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1090"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PublishEvent-发布事件

### PublishEvent-发布事件 

```cpp
void PublishEvent(String name, MapRef value, String tgt = "")
```

**说明：**

> 发布事件。<br>
> tgt = ""，空表示当前策略单元；<br>
> tgt = "行情报价"，系统行情报价板的自定义板块；<br>
> tgt = "移动端"，移动端 事件目标；<br>
> tgt = "所有订阅者", 发布到所有订阅者事件目标；<br>
> tgt = "公式操作源"，公式操作源组成：公式名@工作区名@组名@单元名。<br>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 事件名称 |
| value  | MapRef | 事件内容 |
| tgt    | String | 事件目标 |

**返回值：** 无

**示例：**

```cpp
Events
    OnReady()
    {    
        Map<String,String> mySyms;//推送自定义合约的MAP
        mySyms["合约集合"]="rb888.SHFE,000001.SZSE";//选股合约
        //自定义行情设置，格式是：一级板块_二级板块
        mySyms["板块名称"]="测试选股_测试";
        mySyms["添加方式"]="append";//更新方式：override,append
        PublishEvent("系统-选股事件", mySyms, "行情报价");//发布选股事件到行情报价
        Print("PublishEvent:" + mySyms["板块名称"]);
    }
```
