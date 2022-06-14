# 攻防世界web目录遍历
* 题目描述
![image](https://user-images.githubusercontent.com/24989246/173491858-b6f1bae4-ab79-4f58-b0b4-3b026552d88e.png)
* 解题思路
1.尝试猜常见的备份文件名，如.bak .back
2.用工具遍历服务器目录，比如 https://github.com/maurosoria/dirsearch 工具
执行命令
```shell
python dirsearch.py -u http://111.200.241.244:59245/ -e *
```
得到文件名
![image](https://user-images.githubusercontent.com/24989246/173491978-5d7886f9-ccd7-49f1-826a-bb3fcabf189d.png)

--------------

# bugku简单模板注入Simple_SSTI_1
* 题目描述
打开直接看源码
![image](https://user-images.githubusercontent.com/24989246/173508561-716d04f7-d0a2-4ce6-bb35-4dc7f317f0fc.png)
* 解题思路
这里了解了一下什么是模板注入
这里针对的是flask模板，config是flask模板中的一个全局对象。包含了所有应用程序的配置值。
注释中有提示是SECRET_KEY
这里直接在url中写上?flag={{config.SECRET_KEY}}
![image](https://user-images.githubusercontent.com/24989246/173509161-edfbc314-00d6-4ea9-8476-5e1db4a44cee.png)
* 模板注入总结
1、什么是SSTI？

SSTI就是服务器端模板注入(Server-Side Template Injection)，实际上也是一种注入漏洞。

可能SSTI对大家而言不是很熟悉，但是相信大家很熟悉SQL注入。实际上这两者的思路都是相同的，因此可以类比来分析。

2、引发SSTI的真正原因

render_template渲染函数的问题

渲染函数在渲染的时候，往往对用户输入的变量不做渲染。

也就是说例如：{{}}在Jinja2中作为变量包裹标识符，Jinja2在渲染的时候会把{{}}包裹的内容当做变量解析替换。比如{{1+1}}会被解析成2。如此一来就可以实现如同sql注入一样的注入漏洞

3、判断类型
![image](https://user-images.githubusercontent.com/24989246/173509402-624cc9f7-36f5-4e23-9e54-d6e8e5358196.png)

