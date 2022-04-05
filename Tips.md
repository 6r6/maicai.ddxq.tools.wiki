要实现半自动下单，你可能会想到模拟点击和接口通讯的方法。在这基础上，还可以通过DNS选优、接口负载测试等方式进一步优化网络和通道。假设现在你已经选择了一条较为艰难的道路，决定通过模拟接口来完成下单的过程，那么你就需要投入相当多的耐心来对整个下单过程进行分析。相对模拟点击的方案，这是一个更加原生更加迅猛的实现方式。

```
# 微信小程序点击事件产生模板信息推送ID --> formID (可为空)
# 本地Cookies --> address_id
# GET /car????dex --> freight_money, freight_discount_money, parent_order_sign, price 
# POST /che????der --> packages[], reserved_time_start, reserved_time_end
# POST /getRe????eTime
# POST /add????rder
```