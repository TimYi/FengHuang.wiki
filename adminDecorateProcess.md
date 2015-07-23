 **请求URL**  
    
    http://www.ifhzj.com/api/admin/decorateProcess

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    day:第几天
    content:装修内容

 **传参字段**

    id:id
    day:第几天
    content:装修内容

 **返回示例**

    {
    "result": {
        "totalCount": 2,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64eb90937014eb90ad45c0000",
                "day": 1,
                "content": "原有电路、上下水检测"
            },
            {
                "id": "404040e64eb90937014eb90edac00001",
                "day": 2,
                "content": "放线定位"
            }
        ]
    },
    "status": "OK"
    }