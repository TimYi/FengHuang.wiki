 
 **请求URL**  
     
    http://101.200.229.135:8080/api/product/packages
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    token:用户凭据
    page:页码
    size:大小
    
 **返回示例**  

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64d8fa9d4014d8fa9e2e10001",
                "menuid": "404040e64d8f7405014d8f740fb40000",
                "menu": "test",
                "brandid": "404040e64d8f7710014d8f771afb0000",
                "brand": "test",
                "title": null,
                "marketPrice": 12,
                "salePrice": 10,
                "housenum": 1,
                "housewarn": false,
                "warnnum": null,
                "description": null,
                "content": "test",
                "mainPic": {
                    "id": "404040e64d8fa9d4014d8fa9e2150000",
                    "url": "localhost:8080/fenghuangzhujia/image/bd285a0f-6694-47eb-8d63-b1cbc12d5207.png"
                },
                "thumbnails": null,
                "pics": [],
                "houseType": null,
                "decorateType": {
                    "id": "404040e64d8f6dc0014d8f6dd8fa0014",
                    "name": "新房到精装",
                    "attr": null,
                    "attr2": null,
                    "type": "decorate"
                },
                "responseType": null,
                "workingDays": null,
                "keywrods": null,
                "details": [
                    {
                        "ordernum": 1,
                        "position": null,
                        "meterial": "白银",
                        "count": "不限",
                        "description": null
                    }
                ]
            }
        ]
    },
    "status": "OK"
    }