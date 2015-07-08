 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/appoint/{id}
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    token:用户凭据
    id:路径参数，预约id

 **返回参数**  
     
    id:id
    code:预约编号，12位，2位代码，6位日期，4位随机尾号
    type:预约类型，详见字典列表——appoint
    mobile:手机号码
    createTime:申请预约时间
    
 **返回示例**  

    {
    "result": {
        "id": "8aac48364db80286014dbd56f3960001",
        "type": {
            "id": "404040e64d8f6dc0014d8f6dd8fa0014",
            "name": "验房",
            "attr": null,
            "attr2": null,
            "type": "appoint"
        },
        "mobile": null, 
    },
    "status": "OK"
    }