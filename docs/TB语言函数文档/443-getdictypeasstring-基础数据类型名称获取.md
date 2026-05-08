---
title: "GetDicTypeAsString-基础数据类型名称获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=443"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "443"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicTypeAsString-基础数据类型名称获取

### GetDicTypeAsString-基础数据类型名称获取

```cpp
String GetDicTypeAsString(String name)
```

**说明：**

> 获取基础数据类型名称。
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
| String | 基础数据类型名称 |

**示例：**

```cpp
Events
    OnInit()
    {
        String keyType = GetDicTypeAsString("TB_INDUSTRY");
        Print("GetDicTypeAsString:" + keyType);
    }
```

**输出：**

> GetDicTypeAsString:字符串型一维数组

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
