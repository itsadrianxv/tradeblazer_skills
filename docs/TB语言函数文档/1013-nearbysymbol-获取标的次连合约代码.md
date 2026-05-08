---
title: "NearbySymbol-获取标的次连合约代码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1013"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1013"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NearbySymbol-获取标的次连合约代码

**说明：**

获取当前策略应用商品次连合约代码或指定合约的次连合约代码

**参数：**

|参数名|类型|说明|
|-|-|-|
|symbol|String|指定合约代码|



**返回值：**

|类型|说明|
|-|-|
|String|次连合约代码|

**示例：**
```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
	{
		If(0 == CurrentBar())
		{
			Print(NearbySymbol());
			Print(NearbySymbol(Symbol()));
		}
	}
```
