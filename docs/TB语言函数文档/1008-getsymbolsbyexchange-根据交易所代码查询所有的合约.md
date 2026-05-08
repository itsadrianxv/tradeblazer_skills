---
title: "GetSymbolsByExchange-根据交易所代码查询所有的合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1008"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1008"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSymbolsByExchange-根据交易所代码查询所有的合约

### GetSymbolsByExchange-根据交易所代码查询所有的合约

```
Integer GetSymbolsByExchange(String exchangeCode,ArrayRef<String> symbols)
```

**变更记录：**
| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.3.5.4 | 添加 ||
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.0.0 | 添加 ||

**说明：**

> 根据交易所代码获取系统中所有有效合约信息。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| exchangeCode       | String |[交易所代码](#52.1 exchange-交易所代码查询表)|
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
        Integer ret = GetSymbolsByExchange("SHFE",symbols);
        print("ret = " + Text(ret) + ",symbols size = " + Text(GetArraySize(symbols)));
        
    }
```
