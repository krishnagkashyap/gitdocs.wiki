[apachemain@apache ~]$ git --version
git version 2.8.3

**Global**

[apachemain@apache ~]$ git config --global user.name "kgurupra"
[apachemain@apache ~]$ git config --global user.email "krishnagkashyap@gmail.com"

[apachemain@apache ~]$ git config --list user.name=kgurupra
user.email=krishnagkashyap@gmail.com

[apachemain@apache ~]$ cat .gitconfig 
[user]
	name = kgurupra
	email = krishnagkashyap@gmail.com

**System**

[apachemain@apache ~]$ sudo git config --system system.name "Git Repo Server 1"
[apachemain@apache ~]$ cat /etc/gitconfig 
[system]
	name = Git Repo Server 1



