 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/case

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    title:标题
    menu:栏目 {
        id
        name
        description
    }
    brand:品牌{
        id
        name
    }
    mainPic:主图 {
        id
        url
    }
    thumbnails:缩略图
    pics:轮播图
    houseArea:房屋面积
    totalPrice:总价格
    category：类型，字典类 {
        id
        name
        type
    }
    style：风格，字典类
    apartmentType:户型
    promise:承诺
    description:描述
    keywords:关键字
    details:装修细节 {
        ordernum:序列 int
        position:装修位置 如厨房 string
        meterial:材料 string
        count:数量 string
        description:细节描述 string
    }
      
 **传参字段**   

    id:id
    title:标题
    menuid:栏目id
    brandid:品牌id
    mainPicFile:主图，input type=file
    thumbnailsFile:缩略图
    picFiles:轮播图
    houseArea:房屋面积
    totalPrice:总价格
    categoryid:类型id，字典类别——category
    styleid:风格id，字典类别——style
    apartmentTypeId:户型id，字典类别——apartment
    promise:承诺
    description:描述
    keywords:关键字
    details:装修细节 {
        ordernum:序列 int
        position:装修位置 如厨房 string
        meterial:材料 string
        count:数量 string
        description:细节描述 string
    }

 **返回示例**  

    {
    "result": {
        "totalCount": 2,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64d8fcb55014d8fcb65760001",
                "title": "test",
                "menu": {
                    "id": "404040e64d8f7405014d8f740fb40000",
                    "name": "test",
                    "description": null
                },
                "brand": {
                    "id": "404040e64d8f7710014d8f771afb0000",
                    "name": "test"
                },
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
                "menu": {
                    "id": "404040e64d8f7405014d8f740fb40000",
                    "name": "test",
                    "description": null
                },
                "brand": {
                    "id": "404040e64d8f7710014d8f771afb0000",
                    "name": "test"
                },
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