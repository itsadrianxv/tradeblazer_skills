---
title: "GetSymbolContracts-获取品种合约集合"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=995"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "995"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSymbolContracts-获取品种合约集合

### GetSymbolContracts-获取品种合约集合 

```cpp
Bool GetSymbolContracts(String code, String exch, Integer category, ArrayRef<String> contracts, TimeStamp dateTime = -1)
```

**说明：**

> 获取品种合约集合。 <br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| code       | String | 品种 |
| exch       | String | 交易所 |
| category   | Integer         | <a href="/helper?product_id=999&search=商品大类信息&type=search" target=_blank>商品大类信息</a> |
| contracts  | ArrayRef&lt;String&gt; | 品种合约集合 |
| dateTime   | TimeStamp         | 截面<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示获取成功或失败 |

**示例：**

```cpp
Events
    OnInit()
    {
         Array<String> contracts;
         //获取品种合约集合
         Bool ret = GetSymbolContracts("ag", "SHFE", Enum_CategoryFutures, contracts, -1);
         Print("GetSymbolContracts:" + IIFString(ret, "True", "False") + "," + TextArray(contracts));
    }
```
