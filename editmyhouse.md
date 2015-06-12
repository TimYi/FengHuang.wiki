 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/house/id
    
 **请求方式**  
    
    POST  

 **请求参数**  
     
    token:用户凭据
    cityId：城市id
    districtName:小区名称
    houseTypeId：房屋类型id
    decorateTypeId：装修类型id
    area：房屋面积
    decorateBudget：装修预算
    launchDate:交房日期（yyyy-MM-dd）
    decorateDate：装修日期(yyyy-MM-dd)

 **返回参数**  
     
    id:id
    user:用户信息
    city:城市信息 {
        id
        name：城市名称
        level：区域等级
        upperArea：上级区域信息，和城市信息相同结构
    }
    districtName:小区名称
    houseType:住宅类型，为字典类型。公寓，复式，别墅
    decorateType：装修类型，为字典类型。简装、精装、旧房改造
    area：房屋面积
    decorateBudget：装修预算
    launchDate:交房日期（yyyy-MM-dd）
    decorateDate：装修日期(yyyy-MM-dd)

 **返回示例**  

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "404040e64dd668df014dd669007f0000",
                "content": "您有一条消息",
                "user": {
                    "id": "404040e64d89ca84014d89cb492d0000",
                    "username": "18612444098",
                    "verified": false,
                    "cnname": null,
                    "realName": null,
                    "ename": null,
                    "sex": null,
                    "mobile": null,
                    "intro": null,
                    "email": null,
                    "qqnum": null,
                    "qqid": null,
                    "weixinnum": null,
                    "weixinid": null,
                    "birthDay": null,
                    "bloodType": null,
                    "constellation": null,
                    "avatar": null,
                    "trade": null,
                    "address": null,
                    "expVal": null,
                    "integra": null,
                    "regTime": null,
                    "regIp": null,
                    "loginTime": null,
                    "loginip": null,
                    "weiboid": null,
                    "infoComplete": false
                },
                "readed": false
            }
        ]
    },
    "status": "OK"
    }