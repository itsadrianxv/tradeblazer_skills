---
title: "GetDicData-根据键名、关联名、时间点获取基础数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=462"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "462"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicData-根据键名、关联名、时间点获取基础数据

### GetDicData-根据键名、关联名、时间点获取基础数据

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.6.0 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

```cpp
Bool GetDicData(String name,String symbol,TimeStamp dateTime,DicDataRef rValue)
```

**说明：**

> 指定键名、关联名、时间点获取基础数据。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持<br>

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name    | String | 基础数据键名 |
| symbol    | String | 基础数据关联名 |
| dateTime   | TimeStamp | 数据时间的<a href="/helper?product_id=999&search=时间点&type=search" target=_blank>时间点</a>,该参数在传入的时候要包含日期 |
| rValue | DicDataRef | 基础数据结构体引用类型 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        //基础数据准备完成，若本地没有基础数据，会异步申请
        DicData result;
        //获取基础数据
        Bool ret = GetDicData("TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN", Symbol,SystemDateTime, result);
        Array<Array<String>> values;
        result.getValue(values);
        Print("GetDicValue:" + IIFString(ret, "True", "False") + ",dataDateTime = " + Text(result.dataDateTime) + ",pubDateTime = " + Text(result.pubDateTime) + ",data=" + TextArray(values));
    }
```
