We are using [GitHub Releases](https://help.github.com/articles/about-releases/) for our release workflow. GitHub Releases are based on [git tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging).

### CI builders

* [Travis CI](https://travis-ci.org/) - for Linux and OSX builds
* [AppVeyor](https://ci.appveyor.com/) - for Windows builds

### Workflow

We only use lightweight tags for releases. This is because as of this writing, AppVeyor cannot start a build when you use annotated tags.

```
$ git checkout master
$ git pull
$ git tag v1.0.0
$ git push --tags
```