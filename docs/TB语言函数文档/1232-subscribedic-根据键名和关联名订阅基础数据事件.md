---
title: "SubscribeDic-根据键名和关联名订阅基础数据事件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1232"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1232"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SubscribeDic-根据键名和关联名订阅基础数据事件

###  SubscribeDic-根据键名和关联名订阅基础数据事件

**变更记录：**

| 版本             | 操作 | 说明 |
| ---------------- | ---- | ---- |
| TBQuantV1.3.6.0  | 添加 |      |
| TBLeaderV1.0.0.0 | 添加 |      |

```cpp
Bool SubscribeDic(String name,String symbol,TimeStamp beginDateTime,TimeStamp endDateTime,Integer flag,Integer dataFlag)
```

**说明：**

> 根据键名和关联名订阅基础数据。<br>

**参数：**

| 参数名        | 类型      | 说明                                                         |
| ------------- | --------- | ------------------------------------------------------------ |
| name          | String    | 基础数据键名                                                 |
| symbol        | String    | 基础数据关联名                                               |
| beginDateTime | TimeStamp | 起始日期时间                                                 |
| endDateTime   | TimeStamp | 结束日期时间                                                 |
| flag          | Integer   | [基础数据回溯方式](https://tbq3.tbquant.net/helper?search=Enum_DicFlag&type=search) |
| dataFlag      | Integet   | [基础数据来源标识](https://tbq3.tbquant.net/helper?search=Enum_DicData&type=search) |

**返回值：**

| 类型 | 说明                                |
| ---- | ----------------------------------- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        SubscribeDic("TB_ROLLOVER_v2",Symbol);
    }

    
    OnDic(StringRef dicName, StringRef dicSymbol, DicDataRef dicValue)
    {
        if(dicName == "TB_ROLLOVER_v2" &&  dicSymbol == Symbol)
        {
            Array<String> values;
            dicValue.getValue(values);
            Print("dataDateTime = "+Text(dicValue.dataDateTime) + ",pubDateTime="+text(dicValue.pubDateTime)+",data="+TextArray(values));
        }
    }
```
备注：  
1、调用了SubscribeDic会根据指定时间范围订阅基础数据，如果调用这个函数会订阅全部基础数据，这样再用getdicvalue会更快一些。  
2、在策略研究和策略优化中必须订阅或Vars下定义变量   
3、调用了订阅函数并且实现OnDic事件会被触发  
4、如果时间范围的参数不填写，默认会取K线的时间范围作为参数。  
5、endDateTime 如果填写，则不会更新最新的基础数据。所以策略交易实时运行，不要填写这个参数。
