 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/unreads
    
 **请求方式**  
    
    GET  

 **请求参数**  
     
    token:用户凭据

 **返回参数**  

    comments:未读评论数量
    coupons:未读优惠券数量
    messages:未读留言数量
    appoints:未查看预约数量
    collects:未查看收藏数量
    orders:待支付订单数量

 **返回示例**  

    {
    "result": {
        "comments": 7,
        "coupons": 0,
        "messages": 4,
        "appoints": 0,
        "collects": 3
    },
    "status": "OK"
    }