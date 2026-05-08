---
title: "CurrentDicCount-基础数据当前时间之前的个数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=445"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "445"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CurrentDicCount-基础数据当前时间之前的个数

### CurrentDicCount-基础数据当前时间之前的个数

```cpp
Integer CurrentDicCount(DicRef<Numeric> value)
Integer CurrentDicCount(DicRef<Array<Numeric>> value)
Integer CurrentDicCount(DicRef<Array<Array<Numeric>>> value)
Integer CurrentDicCount(DicRef<Integer> value)
Integer CurrentDicCount(DicRef<Array<Integer>> value)
Integer CurrentDicCount(DicRef<Array<Array<Integer>>> value)
Integer CurrentDicCount(DicRef<String> value)
Integer CurrentDicCount(DicRef<Array<String>> value)
Integer CurrentDicCount(DicRef<Array<Array<String>>> value)
Integer CurrentDicCount(DicRef<Bool> value)
Integer CurrentDicCount(DicRef<Array<Bool>> value)
Integer CurrentDicCount(DicRef<Array<Array<Bool>>> value)
```

**说明：**

> 当前时间之前有多少条基础数据。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value  | <div style="width:600pt"> DicRef&lt;Numeric&gt;、DicRef<Array&lt;Numeric&gt;>、DicRef<Array<Array&lt;Numeric&gt;>>、DicRef&lt;Integer&gt;、DicRef<Array&lt;Integer&gt;>、DicRef<Array<Array&lt;Integer&gt;>>、DicRef&lt;String&gt;、DicRef<Array&lt;String&gt;>、DicRef<Array<Array&lt;String&gt;>>、DicRef&lt;Bool&gt;、DicRef<Array&lt;Bool&gt;>、DicRef<Array<Array&lt;Bool&gt;>> </div> | 基础数据 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 基础数据当前时间之前的个数 |

**示例：**

```cpp
Vars
    Dic<Array<Array<String>>> dicByTime("TB_COMPANYINFO_SHAREHOLDERSTOPTEN", True, "000001.SZSE");
    Integer limitCount(10);
    Global Integer id(0);
    
Events
    OnInit()
    {
      id = SubscribeBar("000001.SZSE", "1d", 20000101, 20200101);
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        Range[id:id]
        {
            if(CurrentBar == limitCount - 1)
            {
                //设置基础数据属性为按时间回溯
                SetDicFlag(dicByTime, Enum_DicFlag_BackTime);
                //当前时间之前有多少个基础数据
                Integer size = CurrentDicCount(dicByTime);
                Print("CurrentDicCount:" + Text(size));
                Integer i;
                For i = 0 To size - 1
                {
                    Print("dicByTime,time:" + Text(GetDicTime(dicByTime, i)) + ",value:" + TextArray(dicByTime[i]));
                }
            }
        }
    }
```
