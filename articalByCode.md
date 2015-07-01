 
 **请求URL**  
     
    http://101.200.229.135:8080/api/artical/{code}
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    code:文章代码，如：“服务指南”，“支付方式”，对应唯一文章

 **返回参数**  
     
    id:id
    menu:所属栏目
    title:标题
    source:来源
    sourceLink:来源链接
    author:作者名称
    kewwords:关键词
    description:摘要
    content:内容
    mainPic:主图
    thumbnails:缩略图
    pics:轮播图
    hits:点击数
    
 **返回示例**  

    {
    "result": {
        "id": "404040e64db7f302014db7f311720000",
        "menu": null,
        "title": "first artical",
        "source": null,
        "sourceLink": null,
        "author": "Tim",
        "keywords": null,
        "description": null,
        "content": "test content",
        "mainPic": null,
        "thumbnails": null,
        "hits": 0,
        "pics": []
    },
    "status": "OK"
    }