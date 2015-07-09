 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/product

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    name:品牌名称
    ordernum:排序序号
    meterials:素材 {
        id
        ordernum
        pic:素材图片 {
            id
            url
        }
    }
        

 **添加操作参数**

    id:id
    name：品牌名称
    brandId:品牌id

 **修改操作参数**

    id:id
    name：品牌名称
    不能修改所属品牌。

 **返回示例** 
