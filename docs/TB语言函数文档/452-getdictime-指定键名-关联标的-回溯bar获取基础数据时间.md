---
title: "GetDicTime-指定键名、关联标的、回溯bar获取基础数据时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=452"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "452"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicTime-指定键名、关联标的、回溯bar获取基础数据时间

### GetDicTime-指定键名、关联标的、回溯bar获取基础数据时间

```cpp
Numeric GetDicTime(String name, String symbol, Integer lBack = 0)
```

**说明：**

> 指定键名、关联标的、回溯bar获取基础数据时间。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 基础数据的键名 |
| symbol | String | 基础数据的关联名 |
| lBack  | Integer | 当前Bar向前回溯的Bar数，默认值为当前Bar |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 基础数据的时间 |

**示例：**

```cpp
Vars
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
                    Numeric dicTime = GetDicTime("TB_ROLLOVER", "cu888.SHFE", i);
                    Print("GetDicTime:" + Text(dicTime));
                }
            }
        }
    }
```
