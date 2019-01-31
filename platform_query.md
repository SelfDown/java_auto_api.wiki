##查询接口配置
这里就不说以前接口缺点了。直接介绍我这里怎么配置出一个查询接口
### 项目搭建,启动后访问 http://localhost:8080/insight-api.html 选择 点击platform_query
    1. 点击 "新增 platform_query 服务",右侧将显示，platform_query的配置信息 

    2. service 填写 "service_blog_query",服务的唯一标志符号，将用于博客查询

    3. 备注 填写 "博客查询"

    4. sql 填写 查询的基本SQL "select * from blog",这里可以写任意的查询sql,只要sql 能查询成功

    5. login_require 是否需要登录。这里演示先设置为"false",正式环境一般都是"true",需要登录

    6. toTree 是否转为树形结构。这里不需要转，设置为空

    7. 搜索字段 这里默认 page，size,第三列 I表示整形，S表示字符串，第五列 是默认值。这里是用户传递的字段。

    8. 默认查询字段，delete_flag 不用改，这里是用户不能传递的字段

    9. 显示字段 里添加，第一列字段信息，第二列描述信息
       第一列 "id",第二列"id".
       新增item。 第一列 "title",第二列 "标题"
       新增item。第一列  "content",第二列 "内容"

    10.排序字段 选传。第一列字段信息，第二列描述信息，第五列 排序 desc 或者asc。这以创建时间倒序来显示
       第一列 "create_time" 第二列 "创建时间"，第五列"desc"

    11.点击保存。
### 到此接口配置信息已经生成。platform的第一记录service_blog_query就是博客查询的配置信息。查看json 内容。复制json内容,以ajax json方式 向insight/service/result 发http post请求就能获取到该接口的数据。

点击测试，是发了一个请求。可以查看接口数据。

也可以点击"查看json"  复制信息框里{   "service": "service_blog_query" } 复制到 insight/service/result 后的文本框内点击提交可以查看接口返回数据

### http 接口已经生成，点击查看文档，可以查看接口调用方式

