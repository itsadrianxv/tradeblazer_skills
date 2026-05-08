---
title: "GetSymbols-查询所有的合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1006"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1006"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSymbols-查询所有的合约

###  GetSymbols-查询所有的合约

```
Integer GetSymbols(ArrayRef<String> symbols)
```
**变更记录：**
| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.3.5.4 | 添加 ||
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.0.0 | 添加 ||

**说明：**

> 获取系统中所有有效合约信息。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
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
    	Integer ret = GetSymbols(symbols);
    	print("ret = "+Text(ret)+",symbols size = " + Text(GetArraySize(symbols)));
    }
```
