 
 **请求URL**  
     
    http://101.200.229.135:8080/api/page/{pageId}/carousels
    
 **请求方式**  
    
    GET  

 **请求参数**

    pageId:路径参数，对应navigation（导航）的id  

 **返回参数**  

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
    
 **返回示例**  

    {
    "result": [
        {
            "id": "8aac48364e86c3f8014e884ea0090008",
            "page": {
                "id": "404040e64e866c94014e866ca4110000",
                "type": "URL",
                "ordernum": 1,
                "title": "首页",
                "url": "http://101.200.229.135"
            },
            "ordernum": 2,
            "pic": {
                "id": "8aac48364e86c3f8014e884ea0080007",
                "url": "localhost:8080/foundation/media/f60e457c67d0480893283bf40d3c9843.jpg",
                "fileSize": 33955
            },
            "title": "2",
            "content": "2",
            "buttonText": "2",
            "buttonUrl": "2",
            "rightArea": "2222222"
        },
        {
            "id": "8aac48364e86c3f8014e88220b850006",
            "page": {
                "id": "404040e64e866c94014e866ca4110000",
                "type": "URL",
                "ordernum": 1,
                "title": "首页",
                "url": "http://101.200.229.135"
            },
            "ordernum": 3,
            "pic": {
                "id": "8aac48364e86c3f8014e88220b850005",
                "url": "localhost:8080/foundation/media/85f1122c431143bb989d635ad9282e13.gif",
                "fileSize": 4889
            },
            "title": "1",
            "content": "1",
            "buttonText": "1",
            "buttonUrl": "1",
            "rightArea": "youceneirong"
        }
    ],
    "status": "OK"
    }