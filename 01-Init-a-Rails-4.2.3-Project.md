## Create a new Rails project

```shell
$ rvm install 2.2.2
$ rvm use 2.2.2
$ gem install rails --version '4.2.3'
$ rails new notely -d postgresql
$ cd notely
$ git init
$ git add .
$ git commit -m "Init new rails project with 4.2.3"
```

## Create a GitHub repo

Create a new repository in your GitHub account. Follow the instructions to add this repo as a remote for your local project, and push to that remote.

```shell
$ git remote add origin git@github.com:[YOUR GITHUB]/notely.git
$ git push -u origin master
```

### [[Next: Setup|02 Setup]]
