So my current setup is that I've made a fork of the JuliaLang julia git repository.  This is necessary in order to submit PR's and I also use it to maintain branches that contain some of my work that isn't yet ready to submit back to the upstream project.  

# Initial working directory setup

Generally I keep a local working copy of my fork which I create like this:

`$ git clone git@github.com:tgflynn/julia.git julia-dev`

This sets up a remote name'd **origin** which tracks my github repo.

_Note that I am using the git protocol rather than the https protocol to clone my repository.  With github the git protocol runs over ssh and with proper setup, which is described in github documentation, I can push to my repository without having to enter a password._

```
julia-dev$ cd julia-dev
julia-dev$ git remote -v
origin	git@github.com:tgflynn/julia.git (fetch)
origin	git@github.com:tgflynn/julia.git (push)
```

# Keeping a local git repository in sync with upstream

I want my local **master** branch to always be in sync with the upstream **master** (or at least reasonably close, I certainly won't be updating it daily.)  I will never make any of my own changes to the local **master** branch, always making these on separate branches.

To achieve this the first thing we need to do is setup a remote reference to the upstream repository.  

This can be done like this:

```
julia-dev$ git remote add upstream git@github.com:JuliaLang/julia.git

julia-dev$ git remote -v
origin	git@github.com:tgflynn/julia.git (fetch)
origin	git@github.com:tgflynn/julia.git (push)
upstream	git@github.com:JuliaLang/julia.git (fetch)
upstream	git@github.com:JuliaLang/julia.git (push)
```

Now suppose that some time has passed and the upstream **master** has received some new commits.  How can we incorporate these into our local **master** ?  The obvious solution would be to do:

**(DON'T DO THIS)**
```
git checkout master
git pull
```


The problem with `git pull` is that by default it does a `git merge` and that will introduce a merge commit into the local branch that is not present upstream, so it will not result in the desired state.

## Recommended procedure

Instead we should do the following _(there are other methods that will achieve the same thing but I feel this is the cleanest)_:

```
julia-dev$ get checkout master

# Pull in all updated information from the remotes 
# but without changing anything locally.
julia-dev$ git fetch --all --prune

julia-dev$ git rebase -i upstream/master
```

If all goes well this last command should open an editor with a single uncommented line at the top: `noop`.  This is what we want.  When we exit the editor all the commits from **upstream/master** should be applied to the local **master** after which the upstream and local **master** branches should be in sync (we can check that the top commit shown by `git log` has the same hash as the top commit in the upstream repository on github).

# Pushing to GitHub

Once we have our local **master** branch in sync with upstream we may want to push these changes to our forked GitHub repository.  To do this:

```
julia-dev$ git checkout master
julia-dev$ git push origin --force-with-lease
```
# Maintaining a local branch other than **master**

We will usually have branches in our local/forked repositories that contain changes that don't (yet) exist in the upstream repository.

For example my repository currently contains a branch called **pager-branch**.  Assuming that our local **master** branch is in synch with upstream the following procedure should be used to update a local branch with the new upstream commits:

```
julia-dev$ git checkout pager-branch
julia-dev$ git rebase -i master
```

Like when we rebased **master**, this will open an editor.  The difference is that instead of a single `noop` line, there will be a sequence of uncommented lines, each of which corresponds to a commit which exists on **pager-branch** but not on **master**.  So basically what this command does is apply all of our local commits on top of all the new commits from **master** that don't yet exist on **pager-branch**.  When we exit the editor git will attempt to apply these commits.  If we are lucky there will be no conflicts and **pager-branch** will still be working but will incorporate all the new upstream changes.  What to do if conflicts do occur is beyond the scope of this doc and usually will require some amount of actual thought. 


# Recovering from mistakes

It would be impractical to consider here all the possible ways things could go wrong, so we will just mention some key points to keep in mind as well as some git commands that are often useful in these situations.

## Basic principles to avoid losing work

 * Be extremely careful when pushing changes.

   Until changes have been pushed, even in the worst case, you can always recover the previous state of your repository just by throwing away all your local changes and starting over from scratch. **Once changes have been pushed this may no longer be possible.**

 * Be very careful with unchecked in changes.  _These are the easiest to lose._

 * Be cautious when using git commands that rewrite history (such as `git rebase`).

   Most git commands preserve all information that has been checked in.  However this is not the case with commands like `git rebase`.  **If you use `git rebase` and push your changes, information may be lost.**

   Unfortunately this is the most difficult principle to follow because `git rebase` is something we need to use very frequently in order to obtain the repository state we desire.  Hence I can only urge caution.

## Git commands useful for recovery from undesired states

* Temporarily save uncommitted changes

  `git stash`

* Revert uncommitted file changes

  `git checkout <path to file>`

* Revert staged but uncommitted changes 

  `git reset`

  Note: only reverts staging, the file changes in the working directory remain

* Revert current branch to a previous commit

  `git reset --hard HEAD^` _reverts most recent commit_

  `git reset --hard <commit hash>` _revert to a specific commit_

  Note: The `--hard` option discards any changes in the working directory.  If you don't want that use `--soft` instead.
