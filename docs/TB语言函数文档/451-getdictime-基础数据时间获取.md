---
title: "GetDicTime-基础数据时间获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=451"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "451"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicTime-基础数据时间获取

### GetDicTime-基础数据时间获取

```cpp
TimeStamp GetDicTime(DicRef<Numeric> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<Numeric>> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<Array<Numeric>>> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Integer> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<Integer>> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<Array<Integer>>> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<String> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<String>> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<Array<String>>> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Bool> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<Bool>> value, Integer lBack = 0)
TimeStamp GetDicTime(DicRef<Array<Array<Bool>>> value, Integer lBack = 0)
```

**说明：**

> 获取基础数据的时间（与Bar关联）。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value  | <div style="width:510pt"> DicRef&lt;Numeric&gt;、DicRef<Array&lt;Numeric&gt;>、DicRef<Array<Array&lt;Numeric&gt;>>、DicRef&lt;Integer&gt;、DicRef<Array&lt;Integer&gt;>、DicRef<Array<Array&lt;Integer&gt;>>、DicRef&lt;String&gt;、DicRef<Array&lt;String&gt;>、DicRef<Array<Array&lt;String&gt;>>、DicRef&lt;Bool&gt;、DicRef<Array&lt;Bool&gt;>、DicRef<Array<Array&lt;Bool&gt;>> </div> | 基础数据 |
| lBack  | Integer | 当前Bar向前回溯的Bar数，默认值为当前Bar |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 基础数据的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Vars
    Dic<Array<String>> arrDic("TB_ROLLOVER", True, "cu888.SHFE");
    Integer limitCount(10);
    Global Integer id(0);
Events
    OnInit()
    {
        id = SubscribeBar("cu888.SHFE", "1d", 20200101);
    }
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[id:id]
        {
            if(CurrentBar == limitCount - 1)
            {
                Integer i;
                For i = 0 To limitCount - 1
                {
                    //获取基础数据的时间（与Bar关联）
                    Numeric dicTime = GetDicTime(arrDic, i); 
                    Print("dictime:" + Text(dicTime) + ",dicvalue:" + TextArray(arrDic[i]));
                }
            }
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：添加和删除自定义基础数据 ] &type=search" target=_blank>[ 案例：添加和删除自定义基础数据 ] </a>
