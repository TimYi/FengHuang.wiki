 
 **标准返回结果**  
     
    成功返回：
    {
        "result": "返回的数据结果",
        "status": "OK"
    }
    失败返回：
    {
        "code": 121,
        "error": "验证码相关异常",
        "errorDescription": "验证码已过期，请重新输入",
        "status": "ERROR"
    }
    code：后台统一管理的错误码
    error：错误码描述
    errorDescription：具体场景的错误信息，可用这个提示用户。要注意此字段可能为空
    
 **分页返回结果**  
    
    {
    "totalCount": 1,
    "totalPages": 1,
    "page": 1,
    "size": 8,
    "result": []
    }
    totalCount:元素总数
    totalPages：总页数
    page：当前页码
    size：每页大小
    result：分页数据数组