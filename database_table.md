## 数据库表创建
### 为系统创建数据库表
以前写程序，先创建数据库表，然后根据表来写程序。或者写个xml配置文件记录表的表名称和字段信息。这样有一下缺点


    1.数据库迁移比较麻烦。由开发环境切换到正式环境，可能需要手动的拷贝sql，来创建表，或者启动的时候运行一段程序，来更新表结构
    2.更新字段不灵活。像php 中laravel，直接把表删除，然后重新创建。本人就有一次直接把人家线上环境表数据直接全部清空了。
    3.有xml配置文件还是可以，但是维护起来不方便。这里是将配置文件以json 字符串保存在sqlite里。更新时候先检查是否存在，存在则更新，否则创建。这些配置文件能够在线预览和修改

### 项目搭建,启动后访问 http://localhost:8080/insight-api.html 选择 database_table
这里以blog为例，创建一张表，包含title(标题),content(内容)，以及默认创建人，创建时间等等

    1.点击"新增 database_table 服务",右侧将出现 database_table 的配置信息。
    2.service 中填写 "service_table_blog"，这就是这个接口的标志符。访问创建blog表接口必须带上这个标志符，全局唯一。
    3.备注中写一下自己的看的信息，博客表
    4.是否需要登录，"true"。不用变，需要登录才能访问这个接口
    5.table_name 写 "blog"。这个就是以后数据库的表名
    6.字段名称，现在已经有id,name,create_time,create_by,update_time,update_by,delete_flag。不用动。
       点击"新增item",会复制最后一列，修改最后一条记录，
       第一列改为 "title" 
       第二列备注改为"标题"
       第三列 "varchar,255",表示varchar类型，长度255 足够了。
       同样点击"新增item"添加content。
       第一列改为"content"
       第二列改为"内容"
       第三列改为"varchar,8192"
     7.engine innodb 不用变
     8.init_data_service 新建的是初始化数据，暂时没有实现
     9.点击保存。配置信息就生成了。

在database_table 第一条记录就是 service_table_blog。点击测试，会提示需要登录,这里没有介绍到创建用户以及登录，先暂时免登录。然后修改记录将login_require 改为false,
再点击测试，会提示成功。去数据库看看，就会发现创建表blog 表。
### 请记得吧login_require 改为true ,如果不需要登录就能访问接口会很不安全
### 如果创建不成功，检查service_read_source，service_write_source的host,username,password,database 是否配置正确
恭喜！到此创建表配置完成，

