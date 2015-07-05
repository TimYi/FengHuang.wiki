 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/artical

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    code:唯一编码，容易识别。
    menu（栏目管理，暂时用不到） {
        id
        name
        description
    }
    title:标题
    author:作者    string
    content:富文本，内容   
    hits:点击数     

 **传参字段** 

    id:id
    code:助记标识
    menuid:栏目id
    title:标题
    author:作者
    content:富文本，内容
    hits:点击数

 **返回示例**

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64db7f302014db7f311720000",
                "menu": null,
                "title": "first artical",
                "source": null,
                "sourceLink": null,
                "author": "Tim",
                "keywords": null,
                "description": null,
                "content": "test content",
                "mainPic": null,
                "thumbnails": null,
                "hits": 0,
                "pics": []
            }
        ]
    },
    "status": "OK"
    } 