# pandyle

pandyle是一个基于jquery的MVVM库。它为jquery提供了基本的模板和组件功能。pandyle秉承jquery -- **write less, do more** 的设计理念，主要关注点即在于**简单**，它的大小只有5kb（压缩后），易学易用，努力减少你书写的代码量，并且更贴合传统的jquery的书写方式。

## 为什么要写这个库

现在已经有angular、react、vue等优秀的MVVM框架了，但是**我爱jquery**！所以就想试着为jquery写一个mvvm库来实现数据与视图的分离以及组件化开发的能力。如果你也喜欢jquery，可以来尝试一下这个库。欢迎你的issue和PR！

## 使用方法

下载：npm install pandyle

引入：0.3.0之后的版本支持amd、es6及全局引入的方式。

* 全局引入：使用\<script\>标签引用pandyle.min.js即可。
* amd: 

        define(['jquery', 'pandyle'], function($, Pandyle){
            ...
        })

* es6: 

        import * as $ from 'jquery';
        import * as Pandyle from 'pandyle';
        ...

### **Hello Wrold**
    
*代码示例：hello world*
    
    <!DOCTYPE html>
    <html lang="en">

    <head>
        <meta charset="UTF-8">
        <title>Hello Pandyle</title>
        <script src="../node_modules/jquery/dist/jquery.min.js"></script>
        <script src="../dist/pandyle.min.js"></script>
    </head>

    <body>
        <div class="main">{{message}}</div>
        <script>
            var data = {message: 'hello world'};
            $('.main').vm(data);
        </script>
    </body>

    </html>
