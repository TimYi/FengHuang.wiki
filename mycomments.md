 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/comments?token=fa3f9e6f-2cbe-424a-a2ec-e804960f4aa1
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    token:用户凭据
    page:当前页码
    size:每页数据量

**返回参数**  
     
    id:id
    content:评论内容
    column:栏目标题
    replyNumber:回复数量
    createTime:创建时间
    reply:回复对象 {  
        id:被回复评论id
        name:被回复用户的名称
    }
    
 **返回示例**  

    {
        "result": {
            "totalCount": 0,
            "totalPages": 0,
            "page": 0,
            "size": 2,
            "result": []
        },
        "status": "OK"
    }