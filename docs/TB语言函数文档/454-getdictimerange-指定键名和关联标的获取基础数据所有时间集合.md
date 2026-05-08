---
title: "GetDicTimeRange-指定键名和关联标的获取基础数据所有时间集合"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=454"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "454"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicTimeRange-指定键名和关联标的获取基础数据所有时间集合

### 7.11 GetDicTimeRange-基础数据所有时间集合获取

```
void GetDicTimeRange(Dic value, ArrayRef<Numeric> arr,TimeStamp beginDateTime = 0, TimeStamp endDateTime = -1)
void GetDicTimeRange(Dic value, ArrayRef<TimeStamp> arr,TimeStamp beginDateTime = 0, TimeStamp endDateTime = -1)
```

**说明：**

> 获取当前策略中基础数据所有时间集合。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value     | DicRef<Numeric>、DicRef<Array<Numeric>>、DicRef<Array<Array<Numeric>>>、DicRef<Integer>、DicRef<Array<Integer>>、DicRef<Array<Array<Integer>>>、DicRef<String>、DicRef<Array<String>>、DicRef<Array<Array<String>>>、DicRef<Bool>、DicRef<Array<Bool>>、DicRef<Array<Array<Bool>>> | 需要获取时间集合的基础数据 |
| arr       | ArrayRef<Numeric>、ArrayRef<TimeStamp> | 基础数据的时间集合 |
| beginDateTime | TimeStamp | 开始[时间](#48.14 TimeStamp-毫秒时间),默认从0开始 |
| endDateTime   | TimeStamp | 终止[时间](#48.14 TimeStamp-毫秒时间)，默认最大时间 |

**返回值：**无

**示例：**

```
Vars
    Dic<Array<Array<String>>> arrDic("TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN", False, "000001.SZSE");
Events
    OnReady()
    {
        //基础数据准备完成，若本地没有基础数据，会异步申请
        Array<Numeric> dicTimes;
        GetDicTimeRange(arrDic, dicTimes);//获取当前策略中基础数据所有时间集合
        Print("GetDicTimeRange:" + TextArray(dicTimes));
        
        Array<TimeStamp> dicTimes2;
        GetDicTimeRange(arrDic, dicTimes2);
        Print("GetDicTimeRange:" + TextArray(dicTimes2));
        Integer i;
        For i = 0 To GetArraySize(dicTimes2) - 1
        {
            Print("i:" + Text(i) + ",value:" + Text(dicTimes2[i]));
        }
    }
```

[案例](#50.2 添加和删除自定义基础数据)
