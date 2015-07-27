 **请求URL**  
    
    http://www.ifhzj.com/api/admin/decorateTechnology

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    name:工艺名称
    ordernum:序号
    description:工艺详情
    pic:工艺示意图{id,url}

 **传参字段**

    id:id
    name:工艺名称
    ordernum:序号
    description:工艺详情
    picFile:图片，input type=file

 **返回示例**

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64e860291014e860625c90000",
                "name": "装修流程",
                "ordernum": 0,
                "description": "详细流程",
                "pic": {
                    "id":"1",
                    "url":"http://www.ifhzj.com/media/test.jpg"
                }
            }
        ]
    },
    "status": "OK"
    }
    