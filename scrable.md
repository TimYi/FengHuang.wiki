 
 **请求URL**  
     
    http://101.200.229.135:8080/api/package/scramble
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    token:用户凭据
    id:套餐id
    caseid:案例id，可选
    套餐和案例展示和选择之间的过度，由前端负责。
    
 **返回示例**  
    result中为新生成的订单id

    {
        "result": "8aac48364d949b49014d94b2b3510001",
        "status": "OK"
    }