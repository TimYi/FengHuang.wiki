 
 **请求URL**  
     
    http://101.200.229.135:8080/api/login?username=18612444875&password=123456
    
 **请求方式**  
    
    POST  
 **请求参数**  

    username:用户名
    password:123456
    captcha:图形验证码验证结果，需要通过用户名申请图形验证码

 **返回参数**  

    token:客户端保存，并在之后使用
    profile:用户个人信息
    
 **返回示例**  

    {
    "result": {
        "profile": {
            "id": "404040e64d89ca84014d89cb492d0000",
            "username": "18612444099",
            "verified": true,
            "cnname": "1",
            "realName": "2",
            "ename": "2",
            "sex": {
                "id": "404040e64dd26ab5014dd26ac61f0013",
                "name": "男",
                "attr": null,
                "attr2": null,
                "type": "sex"
            },
            "mobile": "18612444099",
            "intro": "1",
            "email": "3",
            "qqnum": null,
            "qqid": null,
            "weixinnum": null,
            "weixinid": null,
            "birthDay": null,
            "bloodType": null,
            "constellation": null,
            "avatar": null,
            "trade": "IT",
            "address": "",
            "expVal": 0,
            "integra": 0,
            "regTime": null,
            "regIp": null,
            "loginTime": "2015-07-28 10:54:58",
            "loginip": "0:0:0:0:0:0:0:1",
            "weiboid": null,
            "infoComplete": true
        },
        "token": "c6a9793f0fa24bab83b130e1132c5d1b"
    },
    "status": "OK"
    }