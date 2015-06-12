 **套餐概念**  
    
    套餐是一个装修价格，它只代表一个价格（元/m²）。
    在此价格之下，装修风格、装修材料这些，在满足套餐价格基础上，可以灵活组合。由线下管理。

 **套餐相关接口** 

    套餐类型列表：返回所有套餐价格列表，例如：[499,699,818]

    套餐列表：套餐列表的展示，后台将返回以下字段：
    id:套餐id
    salePrice:套餐价格
    description:套餐描述
    totalNumber:总库存
    remainNumber:剩余库存
    decorateType:装修类别，暂时没有列表查询的需要，因此改用string字段
    mainPic:套餐主图 {
        id:id
        url:图片地址
    }

    scrambleStartTime:抢购开始时间（如果为空，表示还没有确定下一次抢购计划）
    scrambleEndTime:抢购截止时间（如果为空，表示抢完才结束）
    appointStartTime:预约开始时间（）
    appointEndTime:预约截止时间

    【注】：预约、抢购状态的判断，应该以下面的状态字段判断，时间仅供前端展示使用。
    scrambleCycleStatus:抢购周期状态，为枚举值：PREPARING 抢购开始之前的准备阶段，SCRAMBLING 抢购中，FINISHED 抢购结束
    appointCycleStatus:预约周期状态，为枚举值：APPOINTING 预约中，CLOSED 关闭预约功能

    hasAppointed:【是否已经预约了指定套餐】，布尔值。这个字段需要传用户token给后台，否则一律显示false
    couldAppoint:【是否可以预约套餐】，布尔值。如果用户信息不完整，或者由于之前预约过其它套餐等不符合预约套餐规则，返回false
    reasonForCantAppoint:【不能预约套餐的原因】，例如：“用户未登录”，“预约未开始”，“预约期已结束”，“一个月内不能重复预约”
    
    前端需要根据用户是否登录，以及hasAppointed和couldAppoint字段，展示套餐的不同状态。例如：
    1、用户未登录，套餐上显示预约，或者其它信息，引导用户登录，并完善个人信息。
    2、用户已经登录，但是没有预约套餐，appointCycleStatus为APPOINTING，则显示预约套餐，引导用户预约。
    3、如果用户已登录，但是没有预约，并且appointCycleStatus为CLOSED，则显示请下次预约之类信息。
    4、用户已登录，并且已经预约，则根据scrambleCycleStatus判断应该显示哪些内容。
    
    
    