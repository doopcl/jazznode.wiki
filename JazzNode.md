Node.js平台Web Server开(wan)发(ju)框架

轻量级的,开源的,使用简单的,可自定义的

***

### 如何使用？

运行环境必须安装Node.js组件（详情请点击：https://nodejs.org/en/）

新安装的node.js环境下需要先安装以下插件（npm包管理工具安装）

> npm install mime

> npm install mysql

> npm install art-template

> npm install formidable

最后在终端或者控制台用node命令运行server_run.js

`xxxxxxxxMac-mini:~ xxxxxxx$ node github/jazznode/server_run.js`

控制台输出 `JazzNode HTTP Server running at http://127.0.0.1:8086` 表示服务已经启动，可以访问该地址，项目内置demo，访问站点首页可看到产品介绍页

***
### v20160414---
* 基本http web server功能（GET,POST请求响应，multipart/form-data表单已支持）；
* 二级URI路由支持，自定义路由表；
* serverpage支持（采用art-template模板渲染），RESTful API原生支持（json格式数据返回），静态资源 的访问支持；
* 可自定义UI的HTTP Error Page