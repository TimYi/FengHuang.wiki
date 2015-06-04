 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/appoint
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    token:用户凭据
    typeid:预约类型id
    mobile:手机号
    areaid:区域id
    address:详细地址
    appointTime:预约时间
    
 **返回示例**  

    {
        "result": {
            "totalCount": 1,
            "totalPages": 1,
            "page": 1,
            "size": 2,
            "result": []
        },
        "status": "OK"
    }