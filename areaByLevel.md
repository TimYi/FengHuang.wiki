 
 **请求URL**  
     
    http://101.200.229.135:8080/api/area/level/{level}
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    level:路径参数，level类型：COUNTRY 国家，PROV 省，CITY 城市，AREA 区域
    
 **返回示例**  

    {
    "result": [
        {
            "id": "404040e64d941482014d94148bb70000",
            "name": "朝阳",
            "level": "AREA"
        }
    ],
    "status": "OK"
    }