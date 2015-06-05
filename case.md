 
 **请求URL**  
     
    http://101.200.229.135:8080/api/product/case/{id}
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    id：路径参数，套餐id

 **返回参数**  
     
    id：id
    title:标题
    menuid:所属栏目id
    munu:栏目名称
    brandid:品牌id
    brand:品牌名称
    mainPic:主图
    thumbnails:缩略图
    pics:轮播图
    houseArea:房屋面积
    totalPrice：总价
    category：类别，详见字典列表——category
    style：风格，详见字典列表——style
    apartmentType:户型，详见字典列表——apartment
    promise：承诺
    descripton:描述
    keywords：关键词
    details：装修细节，是一个数组 [
         ordernum: 序号,
         position: 装修位置,
         meterial: 用材,
         count: 数量,
         description: 描述
    ]

 **返回示例**  

    {
    "result": {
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
    "status": "OK"
    }