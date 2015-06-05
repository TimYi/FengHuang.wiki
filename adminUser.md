 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/user

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    username:用户注册名称
    verified:boolean 用户是否注册
    cnname：中文名称
    ename：英文名称
    avatar：用户头像 {
         id:头像图片id
         url：图片地址
    }
    sex:性别枚举，MAIL FEMAIL MIDDLE
    birthDay:出生日期
    astro:十二星座枚举，
    bloodType:血型枚举
    trade:职业
    liveProv:居住省份
    liveCity:城市
    homeCountry:国家
    cardType:证件类型枚举 
    cardNum:卡号
    intro:个人说明
    email:邮箱
    qqnum:qq号码
    mobile:手机号码
    telephone:电话号码
    addressProv:省份地址
    addressCity:城市地
    addressCountry:国家地址
    address：详细地址
    zipcode:邮编
    expVal:经验值
    integra：积分
    regTime：注册时间
    regIp：注册ip
    loginTime：登录时间
    loginip：登录ip
    qqid：qqid
    weiboid：weiboid
    weixinid：weixinid
        

 **传参字段**    

    没有特殊字段

 **返回示例**

    {
    "result": {
        "id": "404040e64d89ca84014d89cb492d0000",
        "username": "18612444098",
        "roles": [],
        "verified": true,
        "salt": null,
        "authorities": null,
        "question": null,
        "answer": null,
        "cnname": null,
        "ename": null,
        "avatar": null,
        "sex": null,
        "birthDay": null,
        "astro": null
    },
    "status": "OK"
    }
