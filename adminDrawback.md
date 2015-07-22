 **请求URL**  
    
    http://www.ifhzj.com/api/admin/drawback

 **说明** 
 
    退款接口不是一组标准接口，不能添加和修改。它包括四个接口：
    分页查询；详情；批准退款；拒绝退款；

 **显示字段**  

    id:id
    reason:用户申请退款原因
    order:订单信息，和订单管理中一致
    processDate:处理日期
    status:退款状态：WAITING，APPROVE，DISAPPROVE
    reasonForDisapprove:不能退款原因
    authenticater:审核人员，返回审核者user信息

 **分页获取数据**

    url:http://www.ifhzj.com/api/admin/drawback
    method:GET
    参数：page 页码，size 分页大小，status 退款状态：WAITING，APPROVE，DISAPPROVE

 **获取单个数据**

    url:http://www.ifhzj.com/api/admin/drawback/{id}
    method:GET
    参数：id 路径参数，退款id

 **批准退款**

    url:http://www.ifhzj.com/api/admin/drawback/{id}/approve
    method:POST
    参数：id 路径参数，退款id

**拒绝退款**

    url:http://www.ifhzj.com/api/admin/drawback/{id}/disapprove
    method:POST
    参数：id 路径参数，退款id；reason 拒绝退款原因
    
