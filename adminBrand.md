 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/brand

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    name:品牌名称
    ordernum:排序序号
    logo:图片 {
        id
        url
    }
    products:下辖产品 {
        id
        name:产品名称
        ordernum:排序序号
    }
        

 **传参字段**  

    id:id
    name：品牌名称
    ordernum:排序序号
    logoFile:logo图片，input type=file

 **返回示例** 

    {
    "result": {
        "totalCount": 2,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "8aac48364e720e7e014e720ea4dd0000",
                "name": "东鹏",
                "ordernum": 0,
                "logo": {
                    "id": "8aac48364e722cd7014e735866200000",
                    "url": "http://101.200.229.135/media/77c2aa93c42c48aa80bf098dc2f9d01e.gif",
                    "fileSize": 3674
                },
                "products": [
                    {
                        "id": "8aac48364e720e7e014e721286310001",
                        "name": "地面地砖",
                        "ordernum": 0
                    }
                ]
            },
            {
                "id": "8aac48364e722cd7014e735d73b60002",
                "name": "大自然",
                "ordernum": 1,
                "logo": {
                    "id": "8aac48364e722cd7014e735d73b60001",
                    "url": "http://101.200.229.135/media/579bea3e186a47a9a30d57944364bdde.gif",
                    "fileSize": 4889
                },
                "products": []
            }
        ]
    },
    "status": "OK"
    }

 **排序接口**

    url:http://101.200.229.135:8080/api/admin/brand/order
    method:POST
    参数：ids：[id1,id2]形式的id列表