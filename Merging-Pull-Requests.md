To ensure consistent and clean history, pull requests should never be merged using GitHub's user interface. Please follow the process described below instead.

First, add the author's repository as a remote, as showing in the following example:

```
$ git remote add example https://github.com/example/spring-boot
```

If you're using [Hub](https://github.com/github/hub), this is even easier:

```
$ hub remote add example
```

In both cases, a new remote named `example` is created that points to `https://github.com/example/spring-boot`.

Next, check out the branch used for the pull request, creating a local branch named after the pull request as shown in the following example:

```
$ git checkout -b gh-1234 example/some-new-feature
```

The example above creates a local branch named `gh-1234` that will track the `some-new-feature` branch of the `example` remote.

Fetch from `origin` to ensure that you have an up-to-date via of the origin repository, as shown in the following example:

```
$ git fetch origin
```

Rebase the branch on top of the branch into which it will be merged, as shown in the following example:

```
$ git rebase origin/master
```

Fix any conflicts that result from the rebase and amend the commit so that its message matches the project's style and references the pull request (`See gh-1234` or `Closes gh-1234` depending on whether or not a polish commit is in order).

Make any changes that are necessary to polish the contributed code and commit them separately. The title of this commit's message should reference the title of the commit that's being polished. For example, if the original commit's title is `Add support for some new feature` the polishing commit's title should be `Polish "Add support for some new feature"`. Its message should also close the pull request (`Closes gh-1234`, for example).

Check out the branch into which the changes will be merged, as shown in the following example:

```
$ git checkout master
```

Merge the changes. This should be done using `--no-ff` to ensure that a fast-forward merge is not performed and to guarantee the creation of a merge commit. The merge commit makes merged pull requests easier to identify. The title of the merge  commit should reference the pull request that's being merged and the source of the pull request as shown in the following example:

```
$ git merge --no-ff --log -m "Merge pull request #1234 from Emma Jones" gh-1234
```

The example above merges the branch `gh-1234`. The title of the merge commit will be `Merge pull request #1234 from Emma Jones`.

The changes can now be pushed and your local workspace tidied up by deleting your local branch and the remote, as shown in the following example:

```
$ git branch -d gh-1234
$ git remote remove example
```

