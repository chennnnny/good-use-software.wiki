## git-review

`git-review` 是一个工具，用于提交 `git` 分支到 `gerrit`，进行代码审查。

[官网网址](https://docs.openstack.org/infra/git-review/index.html)

## 安装

基于 `python` 的包管理工具 `pip` 进行安装，`Windows` 下的 `python-2.7.17.amd64.msi`[下载](<https://www.python.org/downloads/release/python-2717/>) 默认自带 `pip`，前提是你电脑上已经安装 `python`，安装命令：

```
pip install git-review
```

安装完成之后，可以查看用法：

```
git review -h
```

## 配置

`git-review` 默认情况下，会去查找是否存在名为 `gerrit` 的 `remote` （可以通过 `git remote -v` 查看），如果 `remote gerrit` 存在，`git-review` 会将当前分支提交到远程 `refs/for/master` （注意是 `master` 分支）。

如果 `remote gerrit` 不存在，`git-review` 会在仓库的根目录查找 `.gitreview` 文件，如果文件存在，`git-review` 在第一次运行时会自动根据 `.gitreview` 的信息配置仓库，即：配置 `remote gerrit`。

所以应该新建一个 `.gitreview` 文件，内容如下：

```
[gerrit]
host=your_gerrit_address
port=29418
project=your_project_name
defaultbranch=your_branch_name
```

>  `host` 和 `project` 是必须配置的。
>
> `port (29418)` 、`defaultbranch (master)` 、`defaultremote (gerrit)` 是可选的，如果括号里面的默认值刚好是你想要的话。

## 演示

### 提交审查

由于在 `.gitreview` 里面已经配置了默认分支，所以在命令中可以省略分支名：

```
git review
```

>  提交当前分支 `HEAD` 到远程的 `refs/for/your_branch_name`，

效果如下：

![git-review_ok](images/git-review_ok.png)

### 查询待审查的 `changes`

```
git review -l
```

效果如下：

![git-review_list](images/git-review_list.png)

**还有很多功能可以查询帮助文档**
