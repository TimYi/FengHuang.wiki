 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/brand

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。
    传参字段大部分和显示字段一致，所以只标出特殊字段。

 **显示字段**  

    id:id
    name:品牌名称
    brandType:品牌类型名称
    brandTypeId:品牌id
    subBrands:子品牌列表
        

 **传参字段**  

    name：品牌名称
    brandTypeId:品牌类型id
    superBrandId:上级品牌id

 **返回示例** 

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64d8f7710014d8f771afb0000",
                "name": "test",
                "subBrands": [],
                "brandTypeId":"404040e64d8f7710014d8f771afb0001",
                "brandType": "test"
            }
        ]
    },
    "status": "OK"
    }