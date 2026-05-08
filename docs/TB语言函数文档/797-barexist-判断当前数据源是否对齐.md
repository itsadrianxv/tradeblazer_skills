---
title: "BarExist-判断当前数据源是否对齐"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=797"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "797"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarExist-判断当前数据源是否对齐

### BarExist-判断当前数据源是否对齐  

```cpp
bool BarExist(bool ConsiderTradingTime = true)
```

**说明：**

> 判断当前数据源是否对齐，该函数已废弃，建议使用 <a href="/helper?product_id=999&search=BarExistStatus&type=search" target=_blank>BarExistStatus</a> 代替。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| ConsiderTradingTime | bool |默认为true,考虑交易时间段，不在交易时段的情况，默认是对齐的|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| bool | 当前数据源对齐，返回True,否则返回False |
