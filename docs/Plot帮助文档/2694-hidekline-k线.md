---
title: " \"hideKline\"-K线"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2694"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2694"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

#  "hideKline"-K线

### 6.1 "hideKline"-K线

- K线隐藏 -隐藏图层上的K线，不影响Plot图形的输出。
    > data[i].hideKline();
- 示例

```CPP
Vars
	Plot  plt;
Events
	OnReady()
	{
		Data0.HideKline();
		plt.figure(0);
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt.line("MA1",AverageFC(Close,5));
	}
```
