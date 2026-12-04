---
title: "Deploy effortlessly with Git hooks"
description: "Deploy with Git"
date: 2018-02-05
authors: ["Matthias Dugué"]
---

*alwaysdata* offers many types of remote access to your accounts: SSH, FTP, WebDAV, and more. However, deploying a site
or a service to production sometimes lacks flexibility. So we thought about you.

![](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExemtrNnl1anc5Y3h5Y2FjaTByc3ZnZWhtZWdocnE4Y2gxYTU4bmhmbiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/xT9IgFlWsUMDFzVIu4/giphy.gif)

## Oh yes, *alwaysdata*, tell us about deployment!

In our work as developers, some things are simpler than others. Unfortunately, deployment isn't one of them. Old-school
delivery over FTP, file copy over SFTP, remote patching: there is something for every taste and every project.

A solution such as [Heroku](https://www.heroku.com/) understood this well: the person who writes the code shouldn't
have to deal with deployment issues, but should focus on their job: writing quality code. But not everyone has a DevOps
engineer who puts the latest version into production while you keep working. In this case, you have no choice: you must
do it yourself.

Because developers designed *alwaysdata* hosting, we thought about the right way to deploy to production. We plan to
build a tool to automate deployment processes, but the priority goes to the support of other technologies, such as
**HTTP/2**.

So in the meantime, we tried to make your life easier. Like you, we would rather deliver with a single command line. So
we looked into deployment *through* Git.

<!-- markdownlint-disable-next-line MD026 -->
## Git `push`. Period.

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExZWJ0b3hlOXFnNGVybnE5cjBtbWswajQ5cDVrY2N1YWVybGd4bGY2cCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/5VKbvrjxpVJCM/giphy.gif)

Here is what we offer, like containerized services do: a simple `git push` of a production branch, and you're done.

*TL;DR*: if you are curious and want to understand how it works, read on. If you only want to set up deployment, go
directly to the [alwaysdata/autodeploy-git-hook](https://github.com/alwaysdata/autodeploy-git-hook) GitHub repository,
where a short *README* guides you through the setup.

Let's see how to start. You need:

- **SSH** access for the settings
- your code under version control with **Git**
- knowledge of *git hooks* (but we will explain them)
- ~~eggs, flour, milk~~

### On the server

First, create a Git repository that contains your project on your *alwaysdata* server (of course, adapt the paths as you
like; nothing is mandatory):

```shell
ssh my-account@ssh-my-account.alwaysdata.net
git init --bare ~/my-project.git
```

We initialize the repository as `bare`, which means that it only contains the *config* and *versioning* files. In our
case, because we only want to deploy, we don't need more.

Next, we create a `post-receive` script. As its name suggests, Git calls this script on each `push` to this repository,
with the references to the pushed branch. We use it to test the branch (for example, a branch named `production`), and
to deploy its content to the folder that our Apache instance serves. On your server, create a
`~/my-project.git/hooks/post-receive` file with the following content:

```shell
#!/bin/bash
while read oldrev newrev ref
do
    if [[ $ref = refs/heads/production ]];
    then
        echo "Deploying 'production' branch to production"
        git --work-tree=$HOME/www/my-project --git-dir=$(dirname $PWD) checkout --force production
        exit 0
    fi
done
```

We test that the pushed branch is the `production` branch. If it is, we run a `checkout` to the `~/www/my-project`
folder (the path that you defined for your site in the administration panel), which contains the files that the HTTP
server serves.

Don't forget to make the script executable with `chmod +x ~/my-project.git/hooks/post-receive`.

### On your local machine

Now go back to your local repository on your development machine. Go to your project, and add the deployment
repository that is on your *alwaysdata* server:

```shell
cd my-project
git remote add deploy my-account@ssh-my-account.alwaysdata.net:~/my-project.git
```

That's it! Now you only need to push the `production` branch to this repository, and the deployment is automatic:

```shell
$ git push deploy production
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 291 bytes | 291.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Deploying 'production' branch to production
remote: Already on 'production'
To my-account@ssh-my-account.alwaysdata.net:~/my-project.git
   39949b8..86bd6c7  production -> production
```

From now on, *merge* the latest version to deploy into your `production` branch, run `git push` to the server, and
you're done!

## Yes, but I don't only deploy static files

Indeed, we showed a fairly simple case here, and we know that you probably have other routines to set up during a
deployment.

For example, you might need to restart your Apache instance so that it applies the changes. In this case, add the
following line to the `post-receive` *hook*, right after the `git checkout` instruction:

```shell
curl --basic --user "API_KEY account=ACCOUNT:" --data '' --request POST https://api.alwaysdata.com/v1/site/SITE_ID/restart/
```

This cURL request calls the *alwaysdata* API with your *API key*, *account* name, and the *ID of the site* to restart,
to restart the service transparently.

Again, you have nothing more to do than push the `production` branch.

## More!

![](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExYmU4NHRkdmd3Nnl6OG81eDVwaGV2MGZpdDQ1dTJ6cjB2MG9rMHNzaCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l0Exdm9UbTHAFcJi0/giphy.gif)

You want more? With pleasure!

You probably need to automate the process on several sites. So we released the source code of this small hook in the
[alwaysdata/autodeploy-git-hook](https://github.com/alwaysdata/autodeploy-git-hook) GitHub repository. You can
configure the script with bash variables at the top of the file, so that you have as few changes to make as possible.

However, we know that this script is still basic. You probably have migrations to run on your databases, or calls to
make to update your static *assets* during an upgrade. Feel free to share your needs in the
**[issues](https://github.com/alwaysdata/autodeploy-git-hook/issues)** of the repository, or to submit your
[pull requests](https://github.com/alwaysdata/autodeploy-git-hook/pulls), so that we can improve this tool together.

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExbDBwOGJvZ3NvbGVsNDB0ODA2d2k4MGI4eWN1azUxdG13MTRyd2JyZyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l0ErK5H6exTmBN7ri/giphy.gif)
