 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/forgetPassword
    
 **请求方式**  
    
    POST  

 **请求参数**  

    username:用户名
    telephone:手机号码
    captcha:图形验证码id
    validater:用户输入的图形验证码

 **返回参数**  

    result:
    
 **返回示例**  

    {
        "result": "349791b267314e7aa2b6fac298562a99",
        "status": "OK"
    }