This page is a summary of the [git doc](https://git-scm.com/book/en/v2/Git-Basics-Tagging).

# Git Tagging

Git has the ability to tag specific points in history as being important.

## Listing Tags

```
$ git tag
v0.1
v1.3
```

## Creating Tags

Git uses two main types of tags: lightweight and annotated.

### Annotated Tags

Annotated tags are stored as full objects in the Git database.
They’re

* checksummed;
* contain the tagger
  * name
  * email
  * and date
* have a tagging message
* and can be signed and verified with GNU Privacy Guard (GPG).

#### Creating an Annotated Tag

The easiest way to create an annotated tag in Git is
to specify `-a` when you run the tag command:

```
$ git tag -a v1.4 -m "my version 1.4"
$ git tag
v0.1
v1.3
v1.4
```

The -m specifies a tagging message.

You can see the tag data along with the commit
that was tagged by using the git show command:

```
$ git show v1.4
tag v1.4
Tagger: Ben Straub <ben@straub.cc>
Date:   Sat May 3 20:19:12 2014 -0700

my version 1.4

commit ca82a6dff817ec66f44342007202690a93763949
Author: Scott Chacon <schacon@gee-mail.com>
Date:   Mon Mar 17 21:52:11 2008 -0700

    changed the version number
```

It’s generally recommended that you create annotated tags

## Sharing Tags

By default, the git push command doesn’t transfer tags to remote servers.
You will have to explicitly push tags to a shared server after you have created them.
This process is just like sharing remote branches – you can run

```
git push origin [tagname]
```

If you have a lot of tags that you want to push up at once,
you can also use the `--tags` option to the `git push` command.

This will transfer all of your tags to the remote server that are not already there.

```
git push origin --tags
```

## Checking Out Tags

You can’t really check out a tag in Git, since they can’t be moved around.

### Creating a New Branch

If you want to put a version of your repository in your working directory
that looks like a specific tag, you can create a new branch
at a specific tag with `git checkout -b [branchname] [tagname]`

```
$ git checkout -b version2 v2.0.0
Switched to a new branch 'version2'
```

## Pulling

From [Git Tip of the Week: Tags](http://alblue.bandlem.com/2011/04/git-tip-of-week-tags.html)

For pulling, any tags associated with your current branch
will be fetched when you check it out.
This may result in not having all the tags
in your local repository that the remote repository has.

If you'd like to fetch them all, you can do
`git fetch --tags` to pull them all in,
or `git fetch tag` to pull a single one.

## Further Reading

* [The Git book entry](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
* [The Git docs entry](https://git-scm.com/docs/git-tag)
* [Stack Overflow post](http://stackoverflow.com/a/18223354)
* [GitHowTo](https://githowto.com/tagging_versions)
