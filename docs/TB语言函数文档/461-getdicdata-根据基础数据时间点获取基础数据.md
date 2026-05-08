---
title: "GetDicData-根据基础数据时间点获取基础数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=461"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "461"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicData-根据基础数据时间点获取基础数据

### GetDicData-根据基础数据时间点获取基础数据

**变更记录：** 

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.6.0 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

```cpp
Bool GetDicData(DicRef<Numeric> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<Numeric>> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<Array<Numeric>>> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Integer> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<Integer>> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<Array<Integer>>> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<String> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<String>> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<Array<String>>> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Bool> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<Bool>> dic, TimeStamp dateTime, DicDataRef rValue)
Bool GetDicData(DicRef<Array<Array<Bool>>> dic, TimeStamp dateTime, DicDataRef rValue)
```

**说明：**

> 获取小于等于某个数据时间点的最近一笔基础数据。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持<br>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dic    | DicRef\<Numeric>、DicRef<Array\<Numeric>>、DicRef<Array<Array\<Numeric>>>、DicRef\<Integer>、DicRef<Array\<Integer>>、DicRef<Array<Array\<Integer>>>、DicRef\<String>、DicRef<Array\<String>>、DicRef<Array<Array\<String>>>、DicRef\<Bool>、DicRef<Array\<Bool>>、DicRef<Array<Array\<Bool>>> | 基础数据 |
| dateTime   | TimeStamp | 数据时间的<a href="/helper?product_id=999&search=时间点&type=search" target=_blank>时间点</a>,该参数在传入的时候要包含日期 |
| rValue | DicDataRef | 基础数据结构体引用类型 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```cpp
Vars
    Dic<Array<Array<String>>> arrDic("TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN", False, "000009.SZSE");
Events
    OnReady()
    {
        //基础数据准备完成，若本地没有基础数据，会异步申请
        DicData result;
        //获取基础数据
        Bool ret = GetDicData(arrDic, SystemDateTime, result);
        Array<Array<String>> values;
        result.getValue(values);
        Print("GetDicValue:" + IIFString(ret, "True", "False") + ",dataDateTime = " + Text(result.dataDateTime) + ",pubDateTime = " + Text(result.pubDateTime) + ",data=" + TextArray(values));
    }
```
