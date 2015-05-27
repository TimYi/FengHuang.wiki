 
 **请求URL**  
     
    http://101.200.229.135:8080/api/user/package/{id}
    
 **请求方式**  
    
    POST  
 **请求参数**  
     
    token:用户凭据
    id:套餐订单id，路径参数
    caseid:案例id
    areaid:区域id，详见地区相关接口（暂未发布）
    address:详细地址，用户手写
    houseArea:房屋面积，double值，用户手写
    remark:用户留言，用户的其它需要
    
 **返回示例**  

    {
        "result": "修改成功",
        "status": "OK"
    }