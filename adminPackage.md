 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/package

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    menu:栏目 {
        id
        name
        description
    }
    brand:品牌{
        id
        name
    }
    title:标题
    marketPrice:市场价格
    salePrice:实际售价
    housenum:库存
    housewarn:是否警告 boolean
    warnnum:开始警告数量	
    description:摘要
    content:内容，富文本
    mainPic:主图 {
        id:图片id
        url:图片url
    }
    thumbnails:缩略图
    pics:轮播图片数组	
    houseType:房屋类型 {
        id
        name
        type:类别所属类型，请理解字典列表定义方式
    }
    decorateType:装修类别，字典类
    responseType：半包、全包，字典类
    workingDays:工期 double	
    keywrods:关键字 string
    details:装修细节 {
        ordernum:序列 int
	position:装修位置 如厨房 string
	meterial:材料 string
	count:数量 string
	description:细节描述 string
    }
        

 **传参字段** 
 
    menuid:栏目id
    brandid:品牌id
    title:标题
    marketPrice:市场价格
    salePrice:实际售价
    housenum:库存
    housewarn:是否警告 boolean
    warnnum:开始警告数量	
    description:摘要
    content:内容，富文本
    mainPicFile:图片，直接用input type=file即可
    thumbnailsFile:缩略图
    picFiles:组图，直接用input type=file，name写多个一样的即可。	
    houseTypeId:房屋类型id，
    decorateTypeId:装修
    decorateType:装修类别，字典类
    responseTypeId：全包、半包类型id
    workingDays:工期 double	
    keywrods:关键字 string
    details:装修细节 {
        ordernum:序列 int
	position:装修位置 如厨房 string
	meterial:材料 string
	count:数量 string
	description:细节描述 string
    }  注意，每次details是值类型，每次新增或者更新，都要用嵌套的方式传输details的全部内容。

 **返回示例**  

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64d8fa9d4014d8fa9e2e10001",
                "menu": {
                    "id": "404040e64d8f7405014d8f740fb40000",
                    "name": "test",
                    "description": null
                },
                "brand": {
                    "id": "404040e64d8f7710014d8f771afb0000",
                    "name": "test"
                },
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