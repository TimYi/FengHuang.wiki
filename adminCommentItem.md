 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/commentItem

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    content:评论内容
    reply:回复的评论
    user:用户信息
    ip:ip地址
    sourceid:来源id
    url：来源url

 **传参字段**   

    后台不应该有修改用户评论的权限