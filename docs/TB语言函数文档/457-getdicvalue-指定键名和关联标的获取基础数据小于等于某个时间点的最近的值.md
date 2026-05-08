---
title: "GetDicValue-指定键名和关联标的获取基础数据小于等于某个时间点的最近的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=457"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "457"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicValue-指定键名和关联标的获取基础数据小于等于某个时间点的最近的值

### GetDicValue-指定键名和关联标的获取基础数据小于等于某个时间点的最近的值

```cpp
Bool GetDicValue(String name, String symbol, Numeric time, NumericRef rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<Numeric> rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<Array<Numeric>> rValue)
Bool GetDicValue(String name, String symbol, Numeric time, IntegerRef rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<Integer> rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<Array<Integer>> rValue)
Bool GetDicValue(String name, String symbol, Numeric time, StringRef rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<String> rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<Array<String>> rValue)
Bool GetDicValue(String name, String symbol, Numeric time, BoolRef rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<Bool> rValue)
Bool GetDicValue(String name, String symbol, Numeric time, ArrayRef<Array<Bool>> rValue)
```

**说明：**

> 指定键名和关联标的获取基础数据小于等于某个时间点的最近的值。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 基础数据的键名 |
| symbol | String | 基础数据的关联名 |
| time   | Numeric | 获取数值的时间点,该参数在传入的时候要包含日期,例如20210416.1430这样的形式 |
| rValue | Numeric、Array&lt;Numeric&gt;、Array<Array&lt;Numeric&gt;>、Integer、Array&lt;Integer&gt;、Array<Array&lt;Integer&gt;>、String、Array&lt;String&gt;、Array<Array&lt;String&gt;>、Bool、Array&lt;Bool&gt;、Array<Array&lt;Bool&gt;> | 基础数据的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> values;
        //获取基础数据
        Bool ret = GetDicValue("TB_INDUSTRY", "F101", SystemDateTime, values);
        Print("GetDicValue:" + IIFString(ret, "True", "False") + ",values:" + TextArray(values));
    }
```

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
