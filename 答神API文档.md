# 答神API文档

## 1.查询文章列表

接口名称：api/getList

数据格式：json

提交方式：get

发送参数：{

    'p': 页数(默认0，非必填),

    'state': 筛选属性，可选参数=>热门、未答、关注(默认为空，非必填),

    'tag': 筛选标签(非必填)

    'pageNum': 每页显示个数(默认10，非必填),

    'keywords': 搜索关键词(非必填)

}

接收参数: {

    'numFound': 总结果数，

    'state': 所选的文章状态,

    'tag': 标签,

    'docs': [  // 文章列表

        'title': 标题,

        'tag': 所属标签,

        'pubdate': 文章发布时间戳,

        'id': 文章编号,

        'author': 作者,

        'watcher': 阅读数,

        'reply': 回复数,

        'avatar': 头像数,

        'picture': 文章图片
    
}

## 2.获取登录信息

接口名称：api/login

数据格式：json

提交方式：get

发送参数：{

    'uname': 登录名,

    'password': 登录密码

}

接收参数: {

    'result': 验证结果(1为成功，0为验证失败),

    // 成功则返回以下信息

    'token': 用户 token,

    'userId': 用户标识,

    // 用户级别等信息

}

## 3. 注册接口

接口名称：api/register

数据格式：json

提交方式：get

发送参数：{

    'uname': 手机/邮箱,

    'password': 登录密码

}

接收参数: {

    'result': 验证结果(1为成功，0为注册失败，2为手机号/邮箱重复, 3为格式错误)

}