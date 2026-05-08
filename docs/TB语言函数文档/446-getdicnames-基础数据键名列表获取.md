---
title: "GetDicNames-基础数据键名列表获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=446"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "446"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicNames-基础数据键名列表获取

### GetDicNames-基础数据键名列表获取

```cpp
void GetDicNames(String symbol, ArrayRef<String> names)
```

**说明：**

> 获取基础数据键名列表。 <b style=color:red>TBQuantV1.3.6.0版本后此函数不可用。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持</b>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 关联标的名称 |
| names  | ArrayRef&lt;String&gt; | 基础数据键名列表 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> keys;
        GetDicNames("000001.SZSE", keys);//获取基础数据键名列表
        Print("GetDicNames:" + TextArray(keys));
    }
```

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
