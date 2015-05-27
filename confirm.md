 
 **请求URL**  
     
    http://101.200.229.135:8080/user/package/comfirm/{id}
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    token:用户凭据
    mobile:用户手机号
    validater:验证码，由前端请求验证码接口实现
    确认步骤正式确认订单生效，进入处理流程
    
 **返回示例**  

    {
        "result": "确认成功",
        "status": "OK"
    }