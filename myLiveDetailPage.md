 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/live/{id}/details
    【注】调用此接口，用户可以看到自己的非对外公开直播信息。
    
 **请求方式**  
    
    GET  

 **请求参数**  
     
    token:用户凭据
    id:直播id
    page:页号
    size:大小

 **返回参数**  

    id:id
    day:第几天
    date:日期
    title:当日标题
    tips:温馨提示
    workers:工人 {
        name:姓名
        type:工种，字典类型——worker，前端根据工种自己排布工人显示方式。
    }
    pics:图片组[
        { 
            id:id
            url:访问地址
        }
    ]
    updateTime:更新时间
    
 **返回示例**  

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64e09b62d014e09b640b60000",
                "day": 1,
                "date": "2015-06-19 10:46:55",
                "title": "test",
                "tips": null,
                "workers": [],
                "pics": []
            }
        ]
    },
    "status": "OK"
    }