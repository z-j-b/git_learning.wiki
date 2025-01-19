git init                              #初始化本地仓库                            
git add .                             #跟踪所有改动文件
git add <filename>                    #跟踪指定文件
git commit -m "message"               #提交暂存文件（message是添加描述信息）
git log                               #查看提交历史
git reset --hard commitID             #回退到指定commitID版本
git reset --hard HEAD                 #撤销工作目录中所有未提交文件的修改内容
git reflog                            #查看已删除的提交记录                                
git branch                            #查看本地分支
git branch 分支名                      #创建分支
git checkout 分支名                    #切换分支
git checkout -b 分支名                 #切换到一个不存在的分支
git branch -d 分支名                   #删除分支（不检查）
git branch -D 分支名                   #强制删除分支（不检查）
git tag                               #列出本地标签
git merge 分支名                       #指定分支合并到当前分支
git remote add <远端名称> <仓库路径>    #与远程仓库链接
git push <本地分支名> <远端分支名>      #推送到远程仓库
git push --set-upstream origin master  #推送到远端的同时并且建立起和远端分支的关联关系
git pull                               #下载代码并快速合并所有分支
git pull <remote name> <branch name>   #下载代码并快速合并指定分支

后续详细指令补充
![输入图片说明](https://foruda.gitee.com/images/1737097773194006689/894c35d6_14837069.png "屏幕截图")



![输入图片说明](https://foruda.gitee.com/images/1737097858107795234/053b4627_14837069.png "屏幕截图")


