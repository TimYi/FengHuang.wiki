 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/message

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    content:留言内容
    user:用户信息，详情见user相关接口
    readed:是否已读

 **传参字段**   

    id
    content
    userid
    系统不可以修改留言是否已经读取