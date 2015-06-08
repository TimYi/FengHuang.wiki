 
 **请求URL**  
     
    http://101.200.229.135:8080/api/changePassword
    
 **请求方式**  
    
    POST  
 **请求参数**  

    username:用户名
    oldPassword:旧密码
    newPassword:新密码
    confirmPassword:确认密码，需要和新密码一致。前端也可以提前做验证，但是参数要传过来。
    captcha:图形验证码验证结果，需要通过用户名申请图形验证码

 **返回参数**  

    result:token，客户端保存，并在之后使用
    
 **返回示例**  

    {
        "result": "fa3f9e6f-2cbe-424a-a2ec-e804960f4aa1",
        "status": "OK"
    }