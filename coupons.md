 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/coupons
    
 **请求方式**  
    
    GET  
 **请求参数**  
     
    token:用户凭据
    notUsed:是否只获取未使用且未过期的优惠券，默认为true
    
 **返回示例**  

    {
    "result": [
        {
            "id": "404040e64dae80e2014dae80ed860000",
            "userid": null,
            "name": "test",
            "defid": null,
            "constrain": {
                "id": "404040e64dae78ed014dae78fbd70001",
                "type": "GENERIC",
                "name": "test"
            },
            "constrainType": "GENERIC",
            "constrainName": "test",
            "stragy": {
                "id": "404040e64dae78ed014dae78fbd70002",
                "type": "QUOTA",
                "name": "test",
                "couponsMoney": 12
            },
            "stragyType": "QUOTA",
            "stragyName": "test",
            "couponsMoney": null,
            "expireTime": null,
            "expired": false,
            "used": false
        }
    ],
    "status": "OK"
    }