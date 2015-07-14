 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/carousel

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    page:所属页面 {
        id：id
        type:菜单类型
        ordernum：序号
        title：标题
        url：链接地址
    }
    ordernum:排序字段
    pic:背景图片 {
        id
        url
    }
    title：左侧标题
    content:左侧内容
    buttonText:按钮文字
    buttonUrl：按钮链接
    rightArea：右侧富文本区域

 **传参字段**

    id:id
    pageId:页面id（导航菜单id）
    ordernum:排序字段
    picFile:图片，input type=file
    title：左侧标题
    content:左侧内容
    buttonText:按钮文字
    buttonUrl：按钮链接
    rightArea：右侧富文本区域

 **返回示例**

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "8aac48364e86c3f8014e86ca70170000",
                "page": null,
                "ordernum": 0,
                "pic": null,
                "title": "test",
                "content": "test",
                "buttonText": null,
                "buttonUrl": null,
                "rightArea": null
            }
        ]
    },
    "status": "OK"
    }

 **按照导航菜单id获取导航**

    url：http://101.200.229.135:8080/api/admin/carousel/bypage/{pageId}
    method:GET
    参数:路径参数，pageId
    返回：改pageId下所有轮播

 **排序接口**

    url：http://101.200.229.135:8080/api/admin/carousel/order
    method:POST
    参数：id-ordernum键值对组成的map
    请求参考：一下为通过测试的请求参数，请求方式为application/json
    {
        "404040e64e866c94014e866ca4110000": 1,
        "404040e64e866c94014e866ca4980001": 0
    }
    