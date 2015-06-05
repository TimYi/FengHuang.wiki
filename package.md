 
 **请求URL**  
     
    http://101.200.229.135:8080/api/product/package/{id}
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    id：路径参数，套餐id

**返回参数**  
     
    id:id
    menuid:所属栏目id
    munu:栏目名称
    brandid:品牌id
    brand:品牌名称
    title:标题
    marketPrice:吊牌价（元/平米）
    salePrice:销售价（元/平米）
    housenum:剩余库存
    houswarn:是否开启提醒
    warnnum:提醒库存下线
    description:摘要
    content:富文本区域
    mainPic:主图
    thumbnails:缩略图
    pics:轮播图
    houseType:房屋类别，详见字典列表——house
    decorateType：装修类别，详见字典列表——decorate
    responseType：负责类别，详见字典列表——response
    workingDays：预计工期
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
    },
    "status": "OK"
    }