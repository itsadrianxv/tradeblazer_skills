---
title: "DeleteDicValue-基础数据根据键名、关联名删除"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=458"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "458"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DeleteDicValue-基础数据根据键名、关联名删除

### DeleteDicValue-基础数据根据键名、关联名删除

```cpp
Bool DeleteDicValue(String name, String symbol)
```

**说明：**

> 根据键名、关联名删除基础数据。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 基础数据键名 |
| symbol | String | 关联标的名称 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示删除成功，False表示删除失败 |

**示例：**

```cpp
Vars
    Dic<Array<Numeric>> dicValue1("myBarKey", True, "mySymbol1");
    Dic<Array<Numeric>> dicValue2("myBarKey", True, "mySymbol2");
    Integer limitCount(10);
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(CurrentBar < limitCount)
        {
            Array<Numeric> values;
            ArrayInsert(values, 0, Open);
            ArrayInsert(values, 1, High);
            ArrayInsert(values, 2, Low);
            ArrayInsert(values, 3, Close);
            dicValue1[0] = values;
            dicValue2[0] = values;
            if(CurrentBar == limitCount - 1)
            {
                Array<Numeric> dicTimes;
                GetDicTimeRange(dicValue1, dicTimes);
                Print("dictimes:" + TextArray(dicTimes));
                ArrayClear(dicTimes);
                GetDicTimeRange(dicValue2, dicTimes);
                Print("dictimes:" + TextArray(dicTimes));
                //根据键名删除基础数据
                Bool ret = DeleteDicValue("myBarKey", "mySymbol1");
                Print("DeleteDicValue:" + IIFString(ret, "True", "False"));
                ArrayClear(dicTimes);
                GetDicTimeRange(dicValue1, dicTimes);
                Print("dictimes:" + TextArray(dicTimes));
                ArrayClear(dicTimes);
                GetDicTimeRange(dicValue2, dicTimes);
                Print("dictimes:" + TextArray(dicTimes));
            }
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：添加和删除自定义基础数据 ]&type=search" target=_blank>[ 案例：添加和删除自定义基础数据 ]</a>
