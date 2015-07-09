 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/brand

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    name:品牌名称
    ordernum:排序序号
    logo:图片 {
        id
        url
    }
    products:下辖产品 {
        id
        name:产品名称
        ordernum:排序序号
    }
        

 **传参字段**  

    id:id
    name：品牌名称
    ordernum:排序序号
    logoFile:logo图片，input type=file

 **返回示例** 
