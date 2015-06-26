 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/commentItem
    【注】comment为评论对象，是一个聚合跟，评论为commentItem，所有commentItem都是对comment实体进行评论。
    例如：对某个套餐的评论，comment就是套餐的一个快照，通过id关联，commentItem是具体的每一条评论。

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
    column:栏目名称 string
    type:栏目类型 string
    createTime:创建时间
    replyNumber:回复数量

 **传参字段**   

    后台不应该有修改用户评论的权限