Welcome to the data-multi-subject wiki!

### Add users to AWS

Connect to AWS S3:
https://s3.console.aws.amazon.com/s3/home?region=ca-central-1#

Go to Users:
https://console.aws.amazon.com/iam/home?region=ca-central-1#/users
Enter a desired username (eg jondoe)
Check: Programmatic access
Click "add", and then "Add to group: admin"
Skip the "tag" page,
Click "create user". A page appears, the the KEY and Secret Key. 

### Some notes about git-annex

Config for git-annex is in .git/config:
~~~
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
	ignorecase = true
	precomposeunicode = true
[remote "origin"]
	url = https://github.com/spine-generic/data-multi-subject.git
	fetch = +refs/heads/*:refs/remotes/origin/*
	annex-ignore = true
[branch "master"]
	remote = origin
	merge = refs/heads/master
[annex]
	uuid = 5cdba4fc-8d50-4e89-bb0c-a3a4f9449666
	version = 8
[filter "annex"]
	smudge = git-annex smudge -- %f
	clean = git-annex smudge --clean -- %f
[remote "amazon"]
	annex-s3 = true
	annex-uuid = 5a5447a8-a9b8-49bc-8276-01a62632b502
~~~

## Load git-annex 8 on compute canada

~~~
module load StdEnv/2020  && \
module load git-annex
# sync repository (amazon -> local)
git-annex sync --no-push
~~~
