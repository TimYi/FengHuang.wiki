 
 **请求URL**  
     
    http://www.ifhzj.com/api/page/technologies
    
 **请求方式**  
    
    GET  

 **返回参数**  

    id:id
    name:工艺名称
    ordernum:序号
    description:工艺详情
    pic:工艺示意图{id,url}  
    
 **返回示例**  

    {
    "result": {
        "id": "404040e64e860291014e860625c90000",
        "name": "装修流程",
        "ordernum": 0,
        "description": "详细流程",
        "pic": {
            "id":"1",
            "url":"http://www.ifhzj.com/media/test.jpg"
        }
    },
    "status": "OK"
    }