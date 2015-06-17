 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/comment
    【注】comment为评论对象，是一个聚合跟，评论为commentItem，所有commentItem都是对comment实体进行评论。
    例如：对某个套餐的评论，comment就是套餐的一个快照，通过id关联，commentItem是具体的每一条评论。

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    title:标题 可选
    url:评论文章的url
    sourceid:评论目标唯一标示
    parentid:上级栏目id 可选
    categoryid:类别id 可选
    ownerid:所有人id 可选
    metadata:其它信息
    type:资源类型，方便前端判断：ARTICAL 文章,PACKAGE 套餐,CASE 案例;

 **传参字段** 
    没有特殊字段

 **返回示例** 

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64dc1c189014dc1c196890000",
                "title": null,
                "url": null,
                "sourceid": "123456",
                "parentid": null,
                "categoryid": null,
                "ownerid": null,
                "metadata": null,
                "type": null
            }
        ]
    },
    "status": "OK"
    }