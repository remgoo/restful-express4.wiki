Welcome to the restful-express4 wiki!

http://www.csdn123.com/html/topnews201408/39/8839.htm
通过Express4构建Restful API服务器 - 结合AngularJS前后端分离开发

初衷

    很久没有写Nodejs了,记得去年还很兴致勃勃的打算搞一搞,结果工作一变动大半年都扑在了项目上,玩起了AngularJS.

    最近打算做项目的架构转型,也是受了"前后端二次分离"的大浪潮的影响,看了淘宝中途岛和腾讯的一些案例,觉得Nodejs可以搞搞,所以你懂得~又开始折腾了.


代码写到这里,已经可以跑起一个基本的restful服务器了.上面这套结构是一个简单的分层,当然我个人觉得可以应对大多数web应用.复杂的web应用需要做的就是在这个基础上添加各种中间件,比如身份校验,数据过滤等等.

    github地址:https://github.com/BigKunLun/restful-express4