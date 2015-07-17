 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/order/{id}/calcel
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    token:用户凭据
    id：订单id，
    
 **返回示例**  
    返回订单和订单中商品的信息

    {
    "result": {
        "取消成功"
    },
    "status": "OK"
    }