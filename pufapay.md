 
 **请求URL**  
     
    http://101.200.229.135:8080/api/order/{orderId}/pay/pufa
    
 **请求方式**  
    
    POST 
 **请求参数**  
     
    token:用户凭据
    orderId：订单id，路径参数
    couponsId:用户选择使用的优惠券id数组，后台会判断一种优惠券只能用一张。前台也应该
    根据type字段限制用户一种优惠券只能使用一张。
    payBank:支付银行，详情请见{支付过程}附表A
    accountType:支付方式，详情见{支付过程}附表B

 **返回参数**  
     
    transName:业务名称
    Plain:浦发请求参数
    Signature:浦发签名
    根据浦发页面支付协议，通过这三个参数掉用浦发支付网关。