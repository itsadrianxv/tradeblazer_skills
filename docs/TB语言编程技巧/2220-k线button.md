---
title: "K线BUTTON"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言编程技巧&content_id=2220"
product_id: "991"
keyword: "TB语言编程技巧"
content_id: "2220"
downloaded_at: "2026-05-07T08:05:07.851Z"
---

# K线BUTTON

K线BUTTON
![图片.png](https://attch.tbquant.net/attach/help/pic/article/202301161635593479.png)
~~~cpp
Vars
    //此处添加变量
    Plot plt;
    Global String eventName("event_source");
Events
    //此处实现事件函数

    //初始化事件函数，策略运行期间，首先运行且只有一次，应用在订阅数据等操作
    OnInit()
    {
        //订阅事件
        SubscribeEvent(eventName);
        plt.setOption("button1","x-format","time");
    }

    //Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    OnBar(ArrayRef<Integer> indexs)
    {
        if(CurrentBar() % 10 == 0)
        {
            plt.button(eventName,"button1",Date+time,High,Text(High));
            Plt.button(eventName,"button2",Low,Text(Low));
        }
    }

    OnEvent(StringRef evtName,MapRef<String,String> evtValue)
    {
        //处理事件
        Print(evtName);
        if(evtName == eventName)
        {
            print(TextMap(evtValue));
        }
    }
~~~
