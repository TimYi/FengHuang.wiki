 **URL**
  
    http://101.200.229.135/api/admin/order

 **说明**

    订单后台管理接口不是一组标准接口，没有添加和修改。
    只提供动态查询，单个查询，修改订单状态，按订单状态查询接口。

 **订单显示字段**

    id:id
    code:12位订单编号
    price:订单价格
    status:订单状态 WAITING,PAYED,PROCESSING,COMPLETE,CANCEL,DRAWBACKING,DRAWBACKED;
    name:商品名称
    count:购买数量
    mobile:下单使用的手机号码
    realName:用户真实姓名
    mainPic:商品图片
    user:购买人信息{}
    payTime:支付时间
    updateTime:更新时间

 **动态查询接口**

    地址、参数和其它后台管理动态查询接口一致。

 **单个查询接口**

    和其它后台管理单个查询接口一致。

 **修改订单状态**

    url:http://101.200.229.135/api/admin/order/{id}/changeStatus
    method:POST
    参数：id，路径参数，订单id；status：订单状态，为枚举值： 
    WAITING,PAYED,PROCESSING,COMPLETE,CANCEL

 **按照订单状态分页查询**

    url:http://101.200.229.135/api/admin/order/status/{status}
    method:GET
    参数：status，路径参数，订单状态，为枚举值： 
    WAITING,PAYED,PROCESSING,COMPLETE,CANCEL
    
    