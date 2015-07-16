 **模板引擎说明**

    模板：一组html标签，其中变量用{{name:type:description}}表示，type暂时设为两种，TEXT和IMG，
    name是变量名称，不能重复。
    description是对这个字段的描述。后台会动态的将模板中的变量按顺序解析出来，作为后台的录入参
    数。比如
    <body><a href="{{TEXT:地址}}" style="background-url:({{IMG:背景}})">{{TEXT:标题}}</a>
    这样一个模板，后台会要求按照input=text,input=file,input=text这个顺序生成录入页面。
    在返回给前端的时候，会将TEXT和IMG的地址在后台按照顺序注入给模板，将注入后的结果作为一个字段
    返回给前端。

 **模板字段**

    模板由模板名称、模板示意图、模板内容和后台解析出的模板变量组成。