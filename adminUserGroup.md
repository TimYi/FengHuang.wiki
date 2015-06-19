 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/userGroup

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    name:分组名称
    minExp:最小经验值
    maxExp:最大经验值
    stars:星数
    color:字典类 {
        id
        name：颜色名称
        attr：颜色值（#000000）
    }

 **传参字段**   

    id:id
    name:分组名称
    minExp:最小经验值
    maxExp:最大经验值
    stars:星数
    colorId:字典类id，详见字典列表——color

 **返回示例**   

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64dd649ac014dd649f43f0000",
                "name": "测试组",
                "expVal": 12345,
                "stars": 0,
                "color": null
            }
        ]
    },
    "status": "OK"
    }

 **批量添加** 

    http://101.200.229.135:8080/api/admin/userGroup/addAll
    方法：POST
    contentType:application/json 【注意】

 **请求参数** 

    '[{"id":"404040e64de5887d014de5891d110000","name":"test","minExp":0,"maxExp":10000,"stars":0,"colorId":null},{"id":"404040e64de5887d014de5891d210001","name":"test1","minExp":10002,"maxExp":20000,"stars":0,"colorId":null}]'

    【注意】：如果id为空，则为新增数据，如果id不为空，则认为是更新数据
