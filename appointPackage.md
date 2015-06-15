 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/packageAppoint
    
 **请求方式**  
    
    POST  

 **请求参数**  
     
    token:用户凭据
    decoratePackageId:套餐id
    mobile:电话号码，暂时这个字段不需要传，会默认使用用户绑定手机号码
    realName:用户真实姓名
    validater:根据用户绑定手机号码，发送的短信验证码
    
 **返回示例**  

    {
        "result": {
            "totalCount": 0,
            "totalPages": 0,
            "page": 0,
            "size": 2,
            "result": []
        },
        "status": "OK"
    }