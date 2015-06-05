 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/brandType

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    name:品牌类型名称
    subTypes:子品类别列表        

 **传参字段**

    id
    name 
    superTypeId:上级类别id

 **返回示例** 
    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64d8f761f014d8f76293d0000",
                "name": "test",
                "subTypes": []
            }
        ]
    },
    "status": "OK"
    }