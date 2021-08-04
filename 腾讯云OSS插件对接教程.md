 **第一步：设置插件配置信息** 
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204103_c6de9b57_7397776.png "1.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204116_1c4ce688_7397776.png "2.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204129_d452c2e5_7397776.png "3.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204137_32bb27fd_7397776.png "4.png")
 **第二步：设置存储桶访问权限** 
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204227_ba7ebbc2_7397776.png "5.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204236_ebe92623_7397776.png "6.png")
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204251_a840c3aa_7397776.png "7.png")
第三步：第三步：部署钩子，这里就随便用个部署了，你想部署在哪里这个随你的。腾讯云OSS的钩子为：`{:hook('txhook',['id'=>"demo1",'picurl'=>"photo"])}`，中括号[]两个参数看实际情况就传参。至少需要传第一个参数，如果回调没有浏览图片的话传第一个即可，否则两个参数都需要传，例如我在管理员添加的页面里加个钩子，具体效果展现：
![输入图片说明](https://images.gitee.com/uploads/images/2021/0804/204437_679017e2_7397776.png "8.png")
其他OSS的钩子我就不讲解了，因为阿里云OSS需要备案域名才能正常使用，七牛云OSS也有限制~~~更多钩子使用方法请到：[https://packagist.org/packages/yixuan997/think-addons](https://packagist.org/packages/yixuan997/think-addons)
