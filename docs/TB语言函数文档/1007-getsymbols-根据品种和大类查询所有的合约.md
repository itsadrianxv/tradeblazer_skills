---
title: "GetSymbols-根据品种和大类查询所有的合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1007"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1007"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSymbols-根据品种和大类查询所有的合约

### GetSymbols-根据品种和大类查询所有的合约

```
Integer GetSymbols(String code,Integer category,ArrayRef<String> symbols)
```

**变更记录：**
| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.3.5.4 | 添加 ||
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.0.0 | 添加 ||

**说明：**

> 根据合约和大类获取系统中所有有效合约信息。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| code       | String |指定品种信息,如rb.SHFE;带有[交易所代码](#52.1 exchange-交易所代码查询表)|
| category | Integer |指定商品大类信息，参考对应的[商品大类信息](#47.6 Enum_Category-商品大类)|
| symbols | ArrayRef<String> | 字符串数组引用，存放查询结果|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 查询合约数量等于symbols大小 |

**示例：**

```
Vars
    Array<String> symbols;
Events
    OnReady()
    {
        Integer ret = GetSymbols("rb.SHFE",Enum_CategoryFutures,symbols);
        print("ret = " + Text(ret) + ",symbols size = "+Text(GetArraySize(symbols)));
    }
```
