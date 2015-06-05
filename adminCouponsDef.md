 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/couponsDef

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id：id
    name：优惠券名称
    constrain:限制策略，为多态参数，需要根据type判断要显示哪些字段 {
        id
        name
        type
    }
    stragy:优惠策略，为多态参数，需要根据type判断要显示哪些字段 {  
        id
        name
        type
    }
    expireTime:过期时间
    expired:是否过期
    maxNumber：最大分发数量
    allocatedNumber:已分发数量
    usedUp:是否已经用完，全部分发完会触发usedUp为true，也可以手动设置

 **传参字段**
  
    和显示字段一样。
    constrain和stragy为多态字段，需要根据type传不同的参数，后台也会根据type进行多态解析。
    目前系统里只用到定额无限制优惠券。