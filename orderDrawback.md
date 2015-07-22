 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/order/{id}/drawback
    【注意】：订单增加了两个状态：DRAWBACKING 退款申请中，DRAWBACKED 已退款
    用户除了在WAITING和CANCEL状态下不能退款，在其它状态下都可以退款。

 **请求方式**  
    
    POST  

 **请求参数**  
     
    token:用户凭据
    id：订单id，
    reason：退款原因
    
 **返回示例**  

    退款成功之后，前端刷新订单列表，或者将对应订单状态改为DRAWBACKING对应的显示字段
    （如“退款申请中”）
    {
    "result": {
        "已申请退款，客服将在3-5个工作日内与您联系，请耐心等待。"
    },
    "status": "OK"
    }