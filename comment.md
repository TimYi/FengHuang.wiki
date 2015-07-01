 
 **请求URL**  
     
    http://101.200.229.135:8080/api/comment
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    sourceid:来源id
    column:栏目标题
    type:资源类型，为枚举值：ARTICAL,PACKAGE,CASE,LIVE;
    token:用户凭据
    replyid:如果是回复某条评论，传被评论的id，否则不传
    url:当前地址url，可选
    content:回复的内容
    
 **返回示例**  

    {
    "result": "评论成功",
    "status": "OK"
    }