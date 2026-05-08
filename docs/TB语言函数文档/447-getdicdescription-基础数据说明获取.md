---
title: "GetDicDescription-基础数据说明获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=447"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "447"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicDescription-基础数据说明获取

### GetDicDescription-基础数据说明获取 

```cpp
String GetDicDescription(String name)
```

**说明：**

> 获取基础数据说明。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 基础数据键名 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 基础数据说明 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> keys;
        GetDicNames("000001.SZSE", keys);//获取基础数据键名列表
        Print("GetDicNames:" + TextArray(keys));
        Integer i;
        For i = 0 To GetArraySize(keys) - 1
        {
            String nameDesc = GetDicDescription(keys[i]);//获取基础数据说明
            Print("GetDicDescription:" + nameDesc);
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
