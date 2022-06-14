# 题目描述
![image](https://user-images.githubusercontent.com/24989246/173491858-b6f1bae4-ab79-4f58-b0b4-3b026552d88e.png)
# 解题思路
1.尝试猜常见的备份文件名，如.bak .back
2.用工具遍历服务器目录，比如 https://github.com/maurosoria/dirsearch 工具
执行命令
```shell
python dirsearch.py -u http://111.200.241.244:59245/ -e *
```
得到文件名
![image](https://user-images.githubusercontent.com/24989246/173491978-5d7886f9-ccd7-49f1-826a-bb3fcabf189d.png)

--------------


