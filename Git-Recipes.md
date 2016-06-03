This page is a collection of _How do I do that_ style recipes for using git with Game Camp. If you find yourself looking up how to do a particular task with git, please consider adding a recipe here!

## Forking a project
Whenever you clone a github project, we recommend you fork it first. This makes it easier later, if you want to submit patches upstream.

* Log in to your GitHub account
* Browse to the repository you are interested in (e.g. https://github.com/kivy/kivy)
* Create a fork of the repository by clicking the **fork** button in the top left
* Clone your fork of the repository onto your computer. 
```
git clone https://github.com/username/cloned_repo.git
```
Note: the trailing `.git` is optional.
 
* Add the original repo as a remote source. (See _Create an upstream remote_ below)

## Create an upstream remote
Note: You only need to do this **once** for a given project:

1. List the current configured remote repository for your fork.

```
git remote -v
origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
```

2. Specify a new remote upstream repository that will be synced with the fork.

```
git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git
```

Verify the new upstream repository you've specified for your fork.

```
git remote -v
origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
```

## Syncing your project fork with the latest upstream version

Say I have a personal Github fork of https://github.com/kivy/kivy at https://github.com/llfkj/kivy. Some time has passed since I created the fork, and a number of changes have happened upstream. I want to synchronize my fork with the upstream (kivy) repo. How do I do this?

you need to:
* Create an upstream remote, pointed to the master [kivy](https://github.com/kivy/kivy kivy) repo, and
* fetch and merge from the upstream repo


### Fetch and merge from the upstream repo

1. Change the current working directory to your local project.
```
 $ cd $REPO_ROOT
```

2. Fetch the branches and their respective commits from the upstream repository. Commits to master will be stored in a local branch, upstream/master.

```
$ git fetch upstream
remote: Counting objects: 75, done.
remote: Compressing objects: 100% (53/53), done.
remote: Total 62 (delta 27), reused 44 (delta 9)
Unpacking objects: 100% (62/62), done.
From https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY
 * [new branch]      master     -> upstream/master
```

3. Check out your fork's local master branch.

```
$ git checkout master
Switched to branch 'master'
```

4. Merge the changes from upstream/master into your local master branch. This brings your fork's master branch into sync with the upstream repository, without losing your local changes.

```
$ git merge upstream/master
Updating a422352..5fdff0f
Fast-forward
 README                    |    9 -------
 README.md                 |    7 ++++++
 2 files changed, 7 insertions(+), 9 deletions(-)
 delete mode 100644 README
 create mode 100644 README.md
```

5. If your local branch didn't have any unique commits, Git will instead perform a "fast-forward":

```
$ git merge upstream/master
Updating 34e91da..16c56ad
Fast-forward
 README.md                 |    5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)
```

6. If you have dealt with all the merge conflicts, push it back to your github repo:

```
$ git push origin master
```

## Caching your GitHub password on MacOS
Find out if the osxkeychain credential helper is already installed by trying to run it:

```
$ git credential-osxkeychain
# Test for the cred helper
Usage: git credential-osxkeychain <get|store|erase>
```
If the osxkeychain helper isn't installed, download it with curl:

```
git credential-osxkeychain
# Test for the cred helper
git: 'credential-osxkeychain' is not a git command. See 'git --help'.
curl -s -O \
https://github-media-downloads.s3.amazonaws.com/osx/git-credential-osxkeychain
# Download the helper
chmod u+x git-credential-osxkeychain
# Fix the permissions on the file so it can be run
```

Install the helper into the same directory where Git itself is installed:

```
$ sudo mv git-credential-osxkeychain \
"$(dirname $(which git))/git-credential-osxkeychain"
# Move the helper to the path where git is installed
Password: [enter your password]
```

Tell Git to use osxkeychain using the global credential.helper config:

```
$ cd $REPO_ROOT
$ git config credential.helper osxkeychain
# Set git to use the osxkeychain credential helper
```

If you want to use the helper everywhere, you can also set it globally:
```
$ git config --global credential.helper osxkeychain
```

## Changing your Cached Password in osxkeychain

Method 1: via '''Keychain Access'''

* Spotlight Search bar, search for the Keychain Access app.
* In Keychain Access, search for github.com.
* GitHub Password Entry in KeychainFind the "internet password" entry for github.com.
* Edit or delete the entry accordingly.

Method 2: '''Command line'''

Through the command line, you can use the credential helper directly to erase the keychain entry.

To do this, type the following command:

```
git credential-osxkeychain erase
host=github.com
protocol=https
[Press Return]
```
If it's successful, nothing will print out. To test that it works, try and clone a repository from GitHub. If you are prompted for a password, the keychain entry was successfully deleted.


