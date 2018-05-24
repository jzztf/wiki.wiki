# flask 学习记录

* flask本身的方法
  * render_template

  > 解析html页面

  * url_for

  > 反向生成url, 便于管理

  * redirect

  > 重定向url

  * request

  > 处理页面请求

* 用到的插件
  * flask_login

    * UserMixin
    * current_user
    * login_user
    * logout_user
    * login_required

  * werkzeug.urls
    * url_prase

  * werzeug.security

    * generate_password_hash

    > 生成一个password_hash, 不在数据库保存明文密码

    * check_password_hash

    > 检测password_hash的函数

  * flask_wtf

    * FlaskForm

    > flaskform的一个类, 用于生成form对象

  * wtforms

    * StringField

    > 创建表单的字段类型,字符串类型

    * PasswordField

    > 密码类型

    * BooleanField

    > 布尔值类型

    * SubmitField

    > 提交类型

  * wtfforms.validators

    * DataRequired

    > 验证表单内容有效性,检测是否为空

    * ValidationError

    > 触发有效性的错误

    * Email

    > 验证是否属于邮件格式

    * EqualTo

    > 验证重复密码操作

  * ​


* 视图函数与模版---让页面运行到浏览器上

* 登录页面和逻辑

* 注册页面和逻辑

* 登出和页面保护