---
title: "SetDicFlag-基础数据回溯方式属性设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=444"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "444"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetDicFlag-基础数据回溯方式属性设置

### SetDicFlag-基础数据回溯方式属性设置

```cpp
void SetDicFlag(DicRef<Numeric> value, Integer flag)
void SetDicFlag(DicRef<Array<Numeric>> value, Integer flag)
void SetDicFlag(DicRef<Array<Array<Numeric>>> value, Integer flag)
void SetDicFlag(DicRef<Integer> value, Integer flag)
void SetDicFlag(DicRef<Array<Integer>> value, Integer flag)
void SetDicFlag(DicRef<Array<Array<Integer>>> value, Integer flag)
void SetDicFlag(DicRef<String> value, Integer flag)
void SetDicFlag(DicRef<Array<String>> value, Integer flag)
void SetDicFlag(DicRef<Array<Array<String>>> value, Integer flag)
void SetDicFlag(DicRef<Bool> value, Integer flag)
void SetDicFlag(DicRef<Array<Bool>> value, Integer flag)
void SetDicFlag(DicRef<Array<Array<Bool>>> value, Integer flag)
```

**说明：**

> 设置基础数据回溯方式属性。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value  | <div style="width:530pt"> DicRef&lt;Integer&gt;、DicRef<Array&lt;Integer&gt;>、DicRef<Array<Array&lt;Integer&gt;>>、DicRef&lt;Integer&gt;、DicRef<Array&lt;Integer&gt;>、DicRef<Array<Array&lt;Integer&gt;>>、DicRef&lt;String&gt;、DicRef<Array&lt;String&gt;>、DicRef<Array<Array&lt;String&gt;>>、DicRef&lt;Bool&gt;、DicRef<Array&lt;Bool&gt;>、DicRef<Array<Array&lt;Bool &gt;>> </div> | 基础数据 |
| flag   | Integer | <a href="/helper?product_id=999&search=基础数据回溯方式&type=search" target=_blank>基础数据回溯方式</a> |

**返回值：**无

**示例：**

```cpp
Vars
    Dic<Array<Array<String>>> dicByTime("TB_COMPANYINFO_SHAREHOLDERSTOPTEN", True, "000001.SZSE");
    Dic<Array<Array<String>>> dicByBar("TB_COMPANYINFO_SHAREHOLDERSTOPTEN", True, "000001.SZSE");
    Integer limitCount(10);
    Global Integer id(0);

Events
    OnInit()
    {
        id = SubscribeBar("000001.SZSE", "1mon", 20000101, 20200101);
        Range[id:id]
        {
                SetDicFlag(dicByTime, Enum_DicFlag_BackTime);
                SetDicFlag(dicByBar, Enum_DicFlag_BackBar);
        }
    }

    OnBar(ArrayRef<Integer> indexs)
    {
      Range[id:id]
      {
          if(CurrentBar == limitCount - 1)
            {
                Integer i;
                For i = 0 To limitCount
                {
                    Print("dicByTime,time:" + Text(GetDicTime(dicByTime, i)) + ",value:" + TextArray(dicByTime[i]));
                }
                For i = 0 To limitCount
                {
                    Print("dicByBar,time:" + Text(GetDicTime(dicByBar, i)) + ",value:" + TextArray(dicByBar[i]));
                }
            }
      }
    }
```
