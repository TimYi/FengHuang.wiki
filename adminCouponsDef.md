 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/couponsDef

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    event:触发此定义的事件名称
    name:优惠券名称
    money:优惠券金额
    expireTime:优惠券过期时间
    inUse:是否分发优惠券

 **传参字段** 
 
    暂时与显示字段完全一致
    id:id
    event:触发此定义的事件名称
    name:优惠券名称
    money:优惠券金额
    expireTime:优惠券过期时间
    inUse:是否分发优惠券

 **返回示例**  

    {
    "result": {
        "totalCount": 2,
        "totalPages": 1,
        "page": 1,
        "size": 8,
        "result": [
            {
                "id": "8aac48364e4db803014e4db9f46c0000",
                "event": "appointPackage",
                "name": "预约套餐送您优惠券",
                "money": 200,
                "expireTime": null,
                "inUse": true
            },
            {
                "id": "8aac48364e4db803014e4dbbd7c10001",
                "event": "scramble",
                "name": "抢购送您优惠券",
                "money": 200,
                "expireTime": null,
                "inUse": true
            }
        ]
    },
    "status": "OK"
    }

 **获取事件列表**

    url：http://101.200.229.135:8080/api/admin/couponsDef/events
    method:GET
    返回值：
    一组键值对：key为【事件代码】；value为事件含义，用于前端显示。

 **根据事件代码获取优惠券分配信息**

    url：http://101.200.229.135:8080/api/admin/couponsDef/event/{code}
    method:GET
    请求参数：
    code：路径参数，为“获取事件列表”接口中的【事件代码】。
    返回值：
    优惠券定义详情

    