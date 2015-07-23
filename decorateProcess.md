 
 **请求URL**  
     
    http://101.200.229.135:8080/api/decorateProcess
    
 **请求方式**  
    
    GET  

 **返回参数**  

    id:id
    day:第几天
    content:装修内容  
    
 **返回示例**  

    {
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
    ],
    "status": "OK"
    }