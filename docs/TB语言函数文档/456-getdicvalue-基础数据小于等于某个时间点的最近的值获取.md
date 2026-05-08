---
title: "GetDicValue-基础数据小于等于某个时间点的最近的值获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=456"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "456"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicValue-基础数据小于等于某个时间点的最近的值获取

### GetDicValue-基础数据小于等于某个时间点的最近的值获取

```cpp
Bool GetDicValue(DicRef<Numeric> dic, TimeStamp dateTime, NumericRef rValue)
Bool GetDicValue(DicRef<Array<Numeric>> dic, TimeStamp dateTime, ArrayRef<Numeric> rValue)
Bool GetDicValue(DicRef<Array<Array<Numeric>>> dic, TimeStamp dateTime, ArrayRef<Array<Numeric>> rValue)
Bool GetDicValue(DicRef<Integer> dic, TimeStamp dateTime, IntegerRef rValue)
Bool GetDicValue(DicRef<Array<Integer>> dic, TimeStamp dateTime, ArrayRef<Integer> rValue)
Bool GetDicValue(DicRef<Array<Array<Integer>>> dic, TimeStamp dateTime, ArrayRef<Array<Integer>> rValue)
Bool GetDicValue(DicRef<String> dic, TimeStamp dateTime, StringRef rValue)
Bool GetDicValue(DicRef<Array<String>> dic, TimeStamp dateTime, ArrayRef<String> rValue)
Bool GetDicValue(DicRef<Array<Array<String>>> dic, TimeStamp dateTime, ArrayRef<Array<String>> rValue)
Bool GetDicValue(DicRef<Bool> dic, TimeStamp dateTime, BoolRef rValue)
Bool GetDicValue(DicRef<Array<Bool>> dic, TimeStamp dateTime, ArrayRef<Bool> rValue)
Bool GetDicValue(DicRef<Array<Array<Bool>>> dic, TimeStamp dateTime, ArrayRef<Array<Bool>> rValue)
```

**说明：**

> 获取小于等于某个时间点的最近一笔基础数据的值。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dic    | DicRef&lt;Numeric&gt;、DicRef<Array&lt;Numeric&gt;>、DicRef<Array<Array&lt;Numeric&gt;>>、DicRef&lt;Integer&gt;、DicRef<Array&lt;Integer&gt;>、DicRef<Array<Array&lt;Integer&gt;>>、DicRef&lt;String&gt;、DicRef<Array&lt;String&gt;>、DicRef<Array<Array&lt;String&gt;>>、DicRef&lt;Bool&gt;、DicRef<Array&lt;Bool&gt;>、DicRef<Array<Array&lt;Bool&gt;>> | 基础数据 |
| dateTime   | TimeStamp| 获取数值的<a href="/helper?product_id=999&search=时间点&type=search" target=_blank>时间点</a>,该参数在传入的时候要包含日期,例如20210416.1430这样的形式 |
| rValue | Numeric、Array&lt;Numeric&gt;、Array<Array&lt;Numeric&gt;>、Integer、Array&lt;Integer&gt;、Array<Array&lt;Integer&gt;>、String、Array&lt;String&gt;、Array<Array&lt;String&gt;>、Bool、Array&lt;Bool&gt;、Array<Array&lt;Bool&gt;> | 基础数据的值 |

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
        Array<Array<String>> values;
        //获取基础数据
        Bool ret = GetDicValue(arrDic, SystemDateTime, values);
        Print("GetDicValue:" + IIFString(ret, "True", "False") + ",values:" + TextArray(values));
    }
```

<a href="/helper?product_id=999&search=[ 案例：添加和删除自定义基础数据 ] &type=search" target=_blank>[ 案例：添加和删除自定义基础数据 ] </a>
