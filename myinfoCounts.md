 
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
    【说明】orders数量尚未给出，订单数量显示不应该是已读未读吧？
    你可以先按orders获取订单数量，我核对一下之后加上这个。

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