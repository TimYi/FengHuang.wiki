 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/order/{id}/drawback
    【注意】：订单增加了两个状态：DRAWBACKING 退款申请中，DRAWBACKED 已退款

 **请求方式**  
    
    POST  

 **请求参数**  
     
    token:用户凭据
    id：订单id，
    
 **返回示例**  

    {
    "result": {
        "已申请退款，客服将在3-5个工作日内与您联系，请耐心等待。"
    },
    "status": "OK"
    }