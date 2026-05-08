---
title: "SecondMainSymbol-获取标的次主力合约代码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1011"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1011"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SecondMainSymbol-获取标的次主力合约代码

```cpp
String SecondMainSymbol()
String SecondMainSymbol(String symbol)
```

**变更记录：**
| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.3.8.0 | 添加 ||
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.0.0 | 添加 ||

**说明：**

> 获取当前策略应用商品次主力合约代码或指定合约的次主力合约代码

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 指定合约代码|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 次主力合约代码 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
	{
		If(0 == CurrentBar())
		{
			Print(SecondMainSymbol());
			Print(SecondMainSymbol(Symbol()));
		}
	}
```l(Symbol()));
		}
	}
```
