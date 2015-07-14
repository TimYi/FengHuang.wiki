 **请求URL**  
    
    后台接口都用统一的Controller模板，因此有统一的访问方式：
    1、有各自的basePath，比如admin/user,admin/role，以下路径都以basePath为起始路径。
    查询page接口：basePath?page=1&size=8                   method=GET
    查询全部数据：basePath/all                             method=GET
    查询某个实体接口:basePath/{id}                         method=GET
    添加资源接口：basePath?param1=v1&param2=v2...          method=POST
    修改资源接口：basepath/{id}?param1=v1&param2=v2...     method=POST
    删除资源接口：basepath/{id}                            method=DELETE

 **访问权限**

    目前后台访问需要ADMIN权限，配置了一个用户，私下沟通。

 **登录方式** 
    
    可以采用token方式登录，调用已经公布的登录接口，每次登陆附带token
    也可以采用session方式登录
    /admin/login?username=v1&password=v2                  method=POST
    需要客户端启用cookie保持session状态

 **详细字段** 
    
    具体的资源字段，后面详细补充。