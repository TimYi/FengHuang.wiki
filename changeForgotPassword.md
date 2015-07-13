 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/changeForgotPassword
    
 **请求方式**  
    
    POST  

 **请求参数**  

    username:用户名
    validater:申请忘记密码接口返回的修改凭据
    password:密码，前端做二次密码校验

 **返回参数**  

    result:
    
 **返回示例**  

    {
        "result": "修改成功",
        "status": "OK"
    }