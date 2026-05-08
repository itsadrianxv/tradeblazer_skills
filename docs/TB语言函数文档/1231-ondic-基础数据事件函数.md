---
title: "OnDic-基础数据事件函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1231"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1231"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnDic-基础数据事件函数

### OnDic-基础数据事件函数

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.6.0 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

```cpp
OnDic(StringRef dicName, StringRef dicSymbol, DicDataRef dicValue)
```

**说明：**

> 通知用户订阅的基础数据信息，订阅包括定义基础数据变量和显示调用SubscribeDic订阅函数。<br>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dicName    | StringRef | 基础数据键名 |
| dicSymbol    | StringRef | 基础数据关联名 |
| dicValue    | DicDataRef | 基础数据信息 ||

**返回值：**

无

**示例：**

```cpp
Vars
    Dic<Array<Array<String>>> arrDic("TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN", False, "000010.SZSE"); //定义变量
Events
    OnInit()
    {
        SubscribeDic("TB_ROLLOVER_v2",Symbol); //显示订阅
    }

    
    OnDic(StringRef dicName, StringRef dicSymbol, DicDataRef dicValue)
    {
        if(dicName == "TB_ROLLOVER_v2" &&  dicSymbol == Symbol)
        {
            //进行事件处理1
        }
        if(dicName == "TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN" &&  dicSymbol == Symbol)
        {
            //进行事件处理2
        }
    }
```
