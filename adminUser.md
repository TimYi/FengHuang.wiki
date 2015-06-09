 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/user

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    username:用户名
    verified:是否通过认证
    cnname:中文名（昵称）
    realName:真实姓名
    ename:英文名
    sex:性别，为字典类型 { 
        id
        name:性别名称
    }
    mobile:手机号码
    intro:个人信息
    email:邮箱
    qqnum: qq号码,
    qqid: qqid,
    weixinnum: 微信号码,
    weixinid: 微信id,
    birthDay:生日,
    bloodType:血型，字典类型 {
        id
        name
    }
    constellation:星座，字典类型,
    avata: 头像，媒体类型 {
        id
        url
    }
    trade:职业,
    address:地址,
    expVal:经验值,
    integra:积分,
    regTime:注册时间,
    regIp:注册ip，
    loginTime:登录时间,
    loginip:登录ip,
    weiboid:微博id
        

 **传参字段**    

    id:id
    username:用户名【注：只能用于添加】
    password:密码【注：只能用于添加】
    cnname:中文名（昵称）
    realName:真实姓名
    ename:英文名
    intro:个人信息
    email:邮箱
    birthDay:生日,
    trade:职业,
    address:地址,
    【注意】
    sexId:性别id，详见字典列表——sex
    bloodTypeId：血型id，详见字典列表——blood
    constellationId：星座id，详见字典列表——constellation
    avatarFile：头像，通过input type=file name=avatarFile上传即可

 **返回示例**

    {
    "result": {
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
        "weiboid": null
    },
    "status": "OK"
    }
