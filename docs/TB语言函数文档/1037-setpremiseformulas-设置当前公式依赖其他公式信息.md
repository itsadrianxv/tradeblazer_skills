---
title: "SetPremiseFormulas-设置当前公式依赖其他公式信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1037"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1037"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetPremiseFormulas-设置当前公式依赖其他公式信息

### SetPremiseFormulas-设置当前策略依赖其他公式信息 

```cpp
void SetPremiseFormulas(ArrayRef<String> formulas)
```

**说明：**

> 设置当前策略依赖其他公式信息。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| formulas | Array&lt;string&gt; | 依赖公式集合 |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        //设置依赖公式
        SetPremiseFormulas(["TestEventProxy"]);
    }
    
    OnReady()
    {        
        Map<String, String> tmpEventMap;
        tmpEventMap["代理事件名称"] = "日志文件路径";
        tmpEventMap["日志文件路径"] = "D:\\aaa.txt";
        //发布事件到代理公式TestEventProxy    
        PublishEvent("TestEventProxy", tmpEventMap, "");
    }
```
