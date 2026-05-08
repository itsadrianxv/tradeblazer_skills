---
title: "OnReady的应用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言编程技巧&content_id=2768"
product_id: "991"
keyword: "TB语言编程技巧"
content_id: "2768"
downloaded_at: "2026-05-07T08:05:07.851Z"
---

# OnReady的应用

# OnReady的应用

**学习焦点：**

通过这个案例主要了解如何通过onReady设置保证金率、手续费、滑点、委托偏移和委托映射和忽略，以及数据源不参与策略报告统计。

首先需要注意的三点：

1. 菜单和代码都可以设置这些内容，如果两者设置内容不一样，以哪一个设置为准？

   答：以后设置为准，先运行公式再设置菜单，就是菜单的设置生效；先设置菜单再运行公式，就是公式的设置生效。

2. 这些设置可以对策略单元的不同数据源分开进行设置吗?还是只能所有数据源统一设置？

   答：手续费、滑点和委托偏移委托映射，都可以在函数前面加data[i]来实现只对data[i]进行个性设置。忽略自动交易的相关函数目前还不能区分数据源。

3. 可以在哪些事件中设置这些内容？

   答：手续费滑点可以放在OnReady和OnBar中；委托偏移委托映射 /忽略自动，数据源不参与策略报告统计可以放在Oninit、OnReady和OnBar中。

然后我们分四类来说明分别如何设置：

##### 1. 手续费、滑点设置

   - 手续费的设置的各参数的含义如下：

     SetCommissionRate(Enum_Rate_AmountPerHand, 10.0); 手续费设置为一手10元

     SetCommissionRate(Enum_Rate_PointPerHand, 10.0); 手续费设置为一手10跳

     SetCommissionRate(Enum_Rate_ByFillAmount, 10.0); 手续费设置为成交金额的万分之10

     SetCommissionRate(Enum_Rate_OnlyExit, 10.0); 手续费设置为只对平仓收取

     SetCommissionRate(Enum_Rate_FreeOfExitToday, 10.0); 手续费设置为平今仓免收

   - 手续费实际应用设置：

     比如下图所示的手续费设置，怎么通过代码实现。

     手续费设置一般是要设置两项内容，这样可以用下面的bitor把两个参数括起来。这样就可以实现下图所示的功能。

       ~~~cpp
     SetCommissionRate(BitOr(Enum_Rate_FreeOfExitToday, Enum_Rate_ByFillAmount),1);
       ~~~

     <img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_008.png"  width="" />

     滑点通过下面两个函数实现：

     SetSlippage(Enum_Rate_AmountPerHand, 10.0);  滑点设置为一手10元
     SetSlippage(Enum_Rate_PointPerHand, 10.0);       滑点设置为一手10跳

##### 2. 委托设置

   委托设置分两类，一种是委托价格的偏移，一种是合约的映射设置。

   - 委托价格的偏移通过下面函数实现：

     SetOrderPriceOffset(1);    //按照按叫买叫卖价委托偏移1跳。

   - 委托映射通过下面两个函数实现：

     SetOrderMap2MainSymbol();   // 映射到主力合约

     Bool SetOrderMap2AppointedSymbol(StringArrayRef symbols, NumericArrayRef multiples)    //映射到指定合约，可以指定合约和下单的倍数。

   委托映射可以方便的应用于批量下单指数交易。比如我们自己根据rb1910,i1909,j1909按照手数20：4：1的比例做了一个黑色指数，这个在TBQuant里面可以方便实现，我们这里只说明下单的委托映射环节，如何实现指数成分商品的批量下单。

   我们可以用这样一段代码来实现：

   ~~~cpp
   Events
   OnReady()
   {
       symbols[0] = "rb1910.SHFE";
       Symbols[1] = "i1909.DCE";
       Symbols[2] = "j1909.DCE";
       
       multiples[0] = 20.0;
       multiples[1] = 4.0;
       multiples[2] = 1.0;
   
       SetOrderMap2AppointedSymbol(symbols, multiples);
       SetOrderPriceOffset(1);
   }
   ~~~

   **【特别注意】** 合约的代码后面要加上交易所的代码。

   <img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_009.png"  width="" />

##### 3. 忽略自动交易处理

   忽略自动和清除忽略自动有两类函数：

   - 忽略自动用下面的四个函数，需要指定委托单的类别。

     AddTradeFlag(Enum_Trade_Ignore_Buy);    //忽略多开

     AddTradeFlag(Enum_Trade_Ignore_Sell);    //忽略多平

     AddTradeFlag(Enum_Trade_Ignore_SellShort);    //忽略空开

     AddTradeFlag(Enum_Trade_Ignore_BuyToCover);    //忽略空平

   - 清除忽略自动用下面四个函数，也需要指定委托单的类别。

     ClearTradeFlag(Enum_Trade_Ignore_Buy);    //清除忽略多开
     
     ClearTradeFlag(Enum_Trade_Ignore_Sell);    //清除忽略多平
     
     ClearTradeFlag(Enum_Trade_Ignore_SellShort);    //清除忽略空开
     
     ClearTradeFlag(Enum_Trade_Ignore_BuyToCover);    //清除忽略空平

##### 4. 数据源不参与策略报告统计

   Data[i].AddDataFlag（Enum_Data_NotGenReport）；数据源i不参与策略报告统计。
