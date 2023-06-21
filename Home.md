Welcome to the BasicOne wiki!

## 关于远程git push/pull失败，https的方式已经不适用，采用SSH这种稳定的远程方式更好！
steps:
> 生成SSH密钥对：使用以下命令生成SSH密钥对：
> > `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`


> 将公钥添加到您的GitHub账户中：在GitHub网站上，转到“Settings” > “SSH and GPG keys”，然后单击“New SSH key”按钮。将公钥复制到“Key”文本框中，然后单击“Add SSH key”按钮。

> 将仓库的远程URL更改为SSH协议的URL：使用以下命令将远程URL更改为SSH协议的URL：

> > `git remote set-url origin git@github.com:org-name/repo-name.git`

> > > 其中，org-name是您的GitHub组织名称，repo-name是您的仓库名称。


