---
title: "GetDicSecondKeys-基础数据二级键名获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=448"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "448"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicSecondKeys-基础数据二级键名获取

### GetDicSecondKeys-基础数据二级键名获取

```cpp
void GetDicSecondKeys(String name, ArrayRef<String> keys)
```

**说明：**

> 获取基础数据二级键名。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 基础数据键名 |
| keys   | ArrayRef&lt;String&gt; | 二级键名列表 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> secondKeys;
        GetDicSecondKeys("TB_XDXR", secondKeys);
        Print("GetDicSecondKeys:" + TextArray(secondKeys));
    }
```

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
