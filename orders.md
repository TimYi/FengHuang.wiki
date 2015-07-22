 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/orders
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    token:用户凭据
    page:页码
    size:大小
    status：订单状态，UNCONFIRM 未确认，PROCESSING 进行中，CANCEL 已取消，COMPLETE 已完成
    ，DRAWBACKING 申请退款中，DRAWBACKED 已退款
    
 **返回示例**  

    {
    "result": {
        "totalCount": 2,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64d940a75014d940a812e0001",
                "price": 400,
                "status": "PROCESSING",
                "count": 1,
                "name": null,
                "type": "DECORATE_PACKAGE",
                "mainPic": "localhost:8080/fenghuangzhujia/image/bd285a0f-6694-47eb-8d63-b1cbc12d5207.png",
                "shopid": "0",
                "shop": "fenghuang",
                "good": {
                    "id": "404040e64d940a75014d940a80e00000",
                    "name": null,
                    "price": 12,
                    "realPrice": 10,
                    "shop": {
                        "id": "0",
                        "name": "fenghuang",
                        "title": null
                    },
                    "type": "DECORATE_PACKAGE",
                    "mainPic": "localhost:8080/fenghuangzhujia/image/bd285a0f-6694-47eb-8d63-b1cbc12d5207.png",
                    "mobile": "18612444099",
                    "decoratingPackage": {
                        "id": "404040e64d8fa9d4014d8fa9e2e10001",
                        "menuid": null,
                        "menu": "com.fenghuangzhujia.eshop.core.menu.Menu@76d17ff9",
                        "brandid": null,
                        "brand": "com.fenghuangzhujia.eshop.core.brand.Brand@35b5a0d9",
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
                    },
                    "decorateCase": null,
                    "appointTime": null,
                    "area": {
                        "id": "404040e64d941482014d94148bb70000",
                        "name": "朝阳",
                        "level": "AREA"
                    },
                    "address": "test",
                    "remark": "test",
                    "houseArea": 40
                }
            },
            {
                "id": "8aac48364d949b49014d94b2b3510001",
                "price": 10,
                "status": "UNCONFIRM",
                "count": 1,
                "name": null,
                "type": "DECORATE_PACKAGE",
                "mainPic": "localhost:8080/fenghuangzhujia/image/bd285a0f-6694-47eb-8d63-b1cbc12d5207.png",
                "shopid": "0",
                "shop": "fenghuang",
                "good": {
                    "id": "8aac48364d949b49014d94b2b33e0000",
                    "name": null,
                    "price": 12,
                    "realPrice": 10,
                    "shop": {
                        "id": "0",
                        "name": "fenghuang",
                        "title": null
                    },
                    "type": "DECORATE_PACKAGE",
                    "mainPic": "localhost:8080/fenghuangzhujia/image/bd285a0f-6694-47eb-8d63-b1cbc12d5207.png",
                    "mobile": null,
                    "decoratingPackage": {
                        "id": "404040e64d8fa9d4014d8fa9e2e10001",
                        "menuid": null,
                        "menu": "com.fenghuangzhujia.eshop.core.menu.Menu@76d17ff9",
                        "brandid": null,
                        "brand": "com.fenghuangzhujia.eshop.core.brand.Brand@35b5a0d9",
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
                    },
                    "decorateCase": null,
                    "appointTime": null,
                    "area": null,
                    "address": "test",
                    "remark": null,
                    "houseArea": null
                }
            }
        ]
    },
    "status": "OK"
    }