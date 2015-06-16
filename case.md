 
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
        "id": "404040e64dfb49c7014dfb49d55b0000",
        "name": "凤凰筑家装修案例",
        "packageName": null,
        "style": "美式",
        "space": null,
        "houseType": null,
        "price": 58888,
        "area": 88.85,
        "description": null,
        "code": null,
        "mainPic": null,
        "tags": [
            {
                "name": "简约"
            },
            {
                "name": "厨房"
            },
            {
                "name": "499套餐"
            }
        ]
    },
    "status": "OK"
    }