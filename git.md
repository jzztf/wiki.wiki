[[_TOC_|levels=3]]


## 保存状态

- 第一次保存

```bash
$ git init
$ git add .
$ git commit -m "first backup"

- 恢复之前的版本

```bash
$ git reset --hard
```

- 再次保存状态

```bash
$ git commit -a -m "another backup"
```

## 添加、删除和重命名

- 添加

```bash
$ git add newfile oldfile
```

- 删除

```bash
$ git rm oldfile
```

- 重命名

```bash
$ git mv newfile file
```

## 撤销和重做

- 查看版本

```bash
$ git log
或者
$ git log --pretty=oneline
```

- 撤销

```bash
$ git reset --hard 319d #SHA1哈希值前4位
```

- 重做

```bash
$ git checkout --hard 319d # 加载一个旧记录
```

## 撤销

```bash
$ git revert 319d # 此撤销被当做一个新的提交，可以再git log查到
```

## 变更日志生成

```bash
$ git log > ChangeLog
```

## 下载文件仓库

```bash
$ git clone git://server/path/to/files
```

## 更新仓库

```bash
$ git pull
```

## 查看更改

- 自上次提交后有什么不同

```bash
$ git diff
```

- 自昨天提交后有什么不同

```bash
$ git diff “@{yesterday}”
```

- 特定版本之间有什么不同

```bash
$ git diff 24f4 319d 
```

- 两周前到现在都有什么不同

```bash
$ git watchchanged --since=“2 weeks ago”
```

## 一些参考：

- [git magic](http://www-cs-students.stanford.edu/~blynn/gitmagic/intl/zh_cn/index.html)
- [25个git建议](http://www.techug.com/post/25-git-tips.html)
