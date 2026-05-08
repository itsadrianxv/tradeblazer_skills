---
title: "SetDicValue-基础数据指定键名、关联名、时间写入"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=455"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "455"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetDicValue-基础数据指定键名、关联名、时间写入

### SetDicValue-基础数据指定键名、关联名、时间写入

```cpp
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Numeric rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<Numeric> rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<Array<Numeric>> rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Integer rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<Integer> rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<Array<Integer>> rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, String rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<String> rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<Array<String>> rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Bool rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<Bool> rValue, Bool isPersistence = false)
Bool SetDicValue(String name, String symbol, TimeStamp dateTime, Array<Array<Bool>> rValue, Bool isPersistence = false)
```

**说明：**

> 动态指定键名、关联名、时间写基础数据。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 键名 |
| symbol | String | 关联名 |
| dateTime| TimeStamp| <a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |
| rValue | <div style="width:510pt">Numeric、Array&lt;Numeric&gt;、Array<Array&lt;Numeric&gt;>、Integer、Array&lt;Integer&gt;、Array<Array&lt;Integer&gt;>、String、Array&lt;String&gt;、Array<Array&lt;String&gt;>、Bool、Array&lt;Bool&gt;、Array<Array&lt;Bool&gt;> </div> | 要设置的值 |
| isPersistence | Bool | 是否持久化，默认不持久化 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示写入成功，False表示写入失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> values;
        //获取基础数据
        Bool ret = GetDicValue("TB_INDUSTRY", "F101", SystemDateTime, values);
        Print("GetDicValue:" + IIFString(ret, "True", "False") + ",values:" + TextArray(values));
        //动态指定键名、关联名、时间写基础数据
        SetDicValue("myKey", "mySymbol2", SystemDateTime, values); 
        Array<String> values2;
        //获取基础数据
        ret = GetDicValue("myKey", "mySymbol2", SystemDateTime, values2);
        Print("GetDicValue:" + IIFString(ret, "True", "False") + ",values:" + TextArray(values2));
    }
```

<a href="/helper?product_id=999&search=[ 案例：添加和删除自定义基础数据 ] &type=search" target=_blank>[ 案例：添加和删除自定义基础数据 ] </a>
