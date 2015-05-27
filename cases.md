 
 **请求URL**  
     
    http://101.200.229.135:8080/api/product/cases
    
 **请求方式**  
    
    GET  
 **请求参数**  
    page:页码
    size:大小
    
 **返回示例**  

    {
    "result": {
        "totalCount": 2,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64d8fcb55014d8fcb65760001",
                "title": "test",
                "menuid": "404040e64d8f7405014d8f740fb40000",
                "menu": "test",
                "brandid": "404040e64d8f7710014d8f771afb0000",
                "brand": "test",
                "mainPic": {
                    "id": "404040e64d934f1c014d934f28160000",
                    "url": "localhost:8080/fenghuangzhujia/image/74f1685a-6592-46da-8606-0490adad8bc2.png"
                },
                "thumbnails": null,
                "pics": [],
                "houseArea": null,
                "totalPrice": null,
                "category": null,
                "style": null,
                "apartmentType": {
                    "id": "404040e64d8f6dc0014d8f6dd137000a",
                    "name": "三居室",
                    "attr": null,
                    "attr2": null,
                    "type": "apartment"
                },
                "promise": null,
                "description": null,
                "keywords": null,
                "details": [
                    {
                        "ordernum": 1,
                        "position": null,
                        "meterial": "白银",
                        "count": "不限",
                        "description": null
                    }
                ]
            },
            {
                "id": "404040e64d934c38014d934c48300002",
                "title": "test",
                "menuid": "404040e64d8f7405014d8f740fb40000",
                "menu": "test",
                "brandid": "404040e64d8f7710014d8f771afb0000",
                "brand": "test",
                "mainPic": {
                    "id": "404040e64d934c38014d934c48110000",
                    "url": "localhost:8080/fenghuangzhujia/image/34afbdee-d313-47f7-8cbc-8346b4d7aa9d.png"
                },
                "thumbnails": null,
                "pics": [
                    {
                        "id": "404040e64d934c38014d934c48300001",
                        "url": "localhost:8080/fenghuangzhujia/image/23060d10-02a8-458a-8682-18fc2a875d26.png"
                    }
                ],
                "houseArea": null,
                "totalPrice": null,
                "category": null,
                "style": null,
                "apartmentType": {
                    "id": "404040e64d8f6dc0014d8f6dd137000a",
                    "name": "三居室",
                    "attr": null,
                    "attr2": null,
                    "type": "apartment"
                },
                "promise": null,
                "description": null,
                "keywords": null,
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