
# psr-4和psr-0的区别
[PHP 规范中 PSR-0 和 PSR-4 的区别?](https://learnku.com/laravel/t/61017)

它们非常相似，所以有点混乱也就不足为奇了。总结一下，PSR-0 对 PSR-4 删除的 PEAR 样式的类名有一些向后兼容的特性，因此它只支持命名空间代码。最重要的是，PSR-4 并不强制您将整个名称空间作为目录结构，而是仅将锚定点后面的部分作为目录结构。


例如，如果您定义 `Acme\Foo\`  命名空间锚定在 `src/` 中，使用 PSR-0 这意味着它将在 `src/Acme/Foo/Bar.php` 中查找 `Acme\Foo\Bar` ，而在 PSR-4 中，它将在 `src/Bar.php` 中查找它，从而允许更短的目录结构。 另一方面，有些人更喜欢拥有完整的目录结构以清楚地看到命名空间中有哪些内容，因此您也可以说 `Acme\Foo\` 在 PSR-4标准下的 `src/Acme/Foo` 中，会提供与上述 PSR-0 行为相同的功能。

长话短说，对于新项目以及大多数意图和目的，您可以使用 PSR-4 而忘掉 PSR-0。


***


首先介绍 PSR-0 和 PSR-4 规范这两种规范相似。在composerjson 文件中可以直接添加 autoload 字段实现命名空间到目录的映射，如 Laravel框架中APP 命名空间下类的自动加载设置如下:
```
{
  "autoload": {
    "psr-4":{"App\\":"app/"}    // App\User -> app/User.php
    "psr-0":{"Bpp\\":"bpp/"}    // Bpp\User -> bpp/Bpp/User.php
   }
}
```

这里根据PSR-0和PSR-4规范定义了两个映射关系，即命名空间"App\\"对应目录"app/"和命名空间"Bpp\\"对应目录"bpp/"。在 PSR-4 规范下，假设创建一个app/User.php 文件，则该文件需要包含 App\User 类，也就是说当使用"$user = new \App\User()"语句实例化App\User 类时，autoload 会根据定义的 PSR-4规范到目录app/下查找 User.php 文件;在PSR-0规范下，则需要创建一个 bpp/Bpp/User.php 文件，而该文件中包含 Bpp\User 类。这里的区别就在于 PSR-4 规范的目录不需要添加命名空间"App"，而 PSR-0 规范的目录需要添加命名空间"Bpp"。

***

# composer 命令行
* composer list 获取帮助信息
* composer init 以交互方式填写 composer.json 文件
* composer install 从当前目录下读取 composer.json 文件，处理依赖关系，并安装到 vendor 目录下
* composer update 获取依赖的最新版本，升级 composer.lock 文件
* composer require 添加新的依赖包到 composer.json 文件中并执行更新
* composer search 在当前项目中搜索依赖包
* composer show 列举所有可用的资源包
* composer validate 检测 composer.json 文件是否有效
* composer self-update 将 composer 工具更新到最新版本
* composer create-project 基于 commposer 创建一个新的项目
* composer dump-autuload 在添加新的类和目录映射时更新 autoloader
