## 数据库连接配置
### 这里不同于以往spring boot 配置，以前配置数据信息都在application.properties 指定数据库连接地址、用户名、密码。这里有一下缺点
    1.配置项目后期，application.properties 这个配置文件达到100多行，配置相当多查找相当困难，而且这个配置文件只会一直增加。
    2.维护起来特别麻烦，一改就是很多配置，还怕改错
    3.缺少描述信息。有很多公司是有实施，部署运维一般都是实施。实施很少懂技术，不知道配置的参数什么意思。虽然可以不用知道，但是实施一般都想问。
    4.对于项目接手的技术人员拿着这些配置理解很费力，不知道哪些配置是有用的。哪些配置可以规划到一类
    5.配置文件不能在线更改生效，更改配置必须重启tomcat
### 项目搭建,启动后访问 http://localhost:8080/insight-api.html 选择 database_connection_config
里面配置2个连接。 数据写连接service_write_source，数据读连接service_read_source。这个2个不能删除。项目启动是会默认找这个2个配置，进行数据库连接。点击这两个，依次修改
     

    1.修改 'host,数据库ip'为数据库ip
    2.username 用户名
    3.password 密码
    4.database  数据库名称
    5.property 选填，druid 连接池里属性，这里默认初始化连接2
### 修改保存后可以进行测试，切记数据连接必须是正确的，否则连接池会一直测试连接，最后只能重启tomcat
如果需要测试连接，需要修改fields 属性中connection_update 第5列，改为true保存。最后点击测试。更改当前连接，会提示连接成功。如果只要查看connection_update 第5列改为false。
