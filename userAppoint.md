 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/appoint/{id}
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    token:用户凭据
    id:路径参数，预约id
    
 **返回示例**  

    {
    "result": {
        "id": "8aac48364db80286014dbd56f3960001",
        "type": {
            "id": "404040e64d8f6dc0014d8f6dd8fa0014",
            "name": "新房到精装",
            "attr": null,
            "attr2": null,
            "type": "decorate"
        },
        "address": null,
        "mobile": null,
        "appointTime": null,
        "areaid": null,
        "area": {
            "id": "404040e64d941482014d94148bb70000",
            "name": "朝阳",
            "countryid": null,
            "country": null,
            "cityid": null,
            "city": null,
            "provid": null,
            "prov": null,
            "fullName": "null null null 朝阳"
        }
    },
    "status": "OK"
    }