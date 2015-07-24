 
 **请求URL**  
     
    http://www.ifhzj.com/api/museums
    
 **请求方式**  
    
    GET  

 **请求参数**

    page:页号
    size:分页大小  

 **返回参数**  

    id:id
    name:体验馆名称
    city:城市{id,name,level,code}
    pic:图片{id,url}
    
 **返回示例**  

    {
    "result": {
        "totalCount": 2,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "8aac49ea4ebede21014ebede4f460000",
                "name": "北京体验馆",
                "city": {
                    "id": "404040e64e2a016a014e2a017a7e0004",
                    "name": "北京",
                    "level": "CITY",
                    "code": "010"
                },
                "pic": null
            },
            {
                "id": "8aac49ea4ebede21014ebedeb3df0001",
                "name": "厦门体验馆",
                "city": {
                    "id": "404040e64e2a016a014e2a017a2f0001",
                    "name": "厦门",
                    "level": "CITY",
                    "code": "0592"
                },
                "pic": null
            }
        ]
    },
    "status": "OK"
    }