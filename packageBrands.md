 
 **请求URL**  
     
    http://www.ifhzj.com/api/product/package/{id}/brands
    
 **请求方式**  
    
    GET  

 **请求参数**  

    id:路径参数,套餐id

 **返回参数**  

    第一级返回的是品牌列表：
    id:品牌id
    name：品牌名称
    ordernum:排序字段
    logo：品牌图片 {
        id
        url
    }
    第二级products[]，品牌下辖产品列表：
    id:产品id
    name:产品名称
    ordernum:排序字段
    第三级meterias[]，产品下主材列表：
    id：主材id
    ordernum：排序字段
    pic: 主材图片{
        id
        url
    }
    
    
 **返回示例**  

    {
    "result": [
        {
            "id": "8aac48364e720e7e014e720ea4dd0000",
            "name": "东鹏",
            "ordernum": 0,
            "logo": null,
            "products": [
                {
                    "id": "8aac48364e720e7e014e721286310001",
                    "name": "地面地砖",
                    "ordernum": 0,
                    "meterias": [
                        {
                            "id": "8aac48364e720e7e014e7215fb170002",
                            "ordernum": 0,
                            "pic": null
                        }
                    ]
                }
            ]
        }
    ],
    "status": "OK"
    }