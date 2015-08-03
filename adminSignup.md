 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/signup

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    name:姓名
    telephone:电话
    name2:第二位报名人
    telephone2:第二位报名人电话  
    relation:第二个报名人与第一个报名人的关系

 传参字段与显示字段一致。

 **返回示例** 
  
    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64ef14437014ef145dc390000",
                "telephone": "18612444099",
                "name": "易天明",
                "telephone2": "18545223134",
                "name2": "陈宣宇"
            }
        ]
    },
    "status": "OK"
    }