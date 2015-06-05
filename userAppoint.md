 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/appoint/{id}
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    token:用户凭据
    id:路径参数，预约id

 **返回参数**  
     
    id:id
    type:预约类型，详见字典列表——appoint
    address:地址
    mobile:手机号码
    appointTime:预约时间，格式：yyyy-MM-dd
    area:用户在系统中选择的地区
    address:用户输入的详细地址
    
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