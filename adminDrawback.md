 **请求URL**  
    
    http://www.ifhzj.com/api/admin/drawback

 **字段说明** 
 
    退款接口不是一组标准接口，只提供以下四组接口：
    1、分页查询 2、详情查询 3、批准退款 4、拒绝退款

 **显示字段**  

    id:id
    order:订单内容，建议通过order.code,order.realName,order.mobile显示订单编号和退款人姓名手机号码
    reason:退款原因
    status:退款给状态，枚举值:WAITING，APPROVE，DISAPPROVE
    authenticater:审核人
    processDate:处理日期
    reasonForDisapprove:不批准退款原因

 **分页查询接口**
   
    url:http://www.ifhzj.com/api/admin/drawback
    method:GET
    参数:status 退款状态, page, size
    返回:分页数据

 **详情查询**

    url:http://www.ifhzj.com/api/admin/drawback/{id}
    method:GET
    参数:id 路径参数
    返回:单个退款申请详情

 **批准退款**

    url:http://www.ifhzj.com/api/admin/drawback/{id}/approve
    method:POST
    参数:id 路径参数，退款id
    返回:退款成功的提示信息

 **拒绝退款**

    url:http://www.ifhzj.com/api/admin/drawback/{id}/disapprove
    method:POST
    参数:id 路径参数，退款id, reason 拒绝退款原因
    返回:拒绝退款成功提示信息