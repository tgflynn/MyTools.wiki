So my current setup is that I've made a fork of the JuliaLang julia git repository.  This is necessary in order to submit PR's and I also use it to maintain branches that contain some of my work that isn't yet ready to submit back to the upstream project.  

# Initial working wirectory setup

Generally I keep a local working copy of my fork which I create like this:

`$ git clone git@github.com:tgflynn/julia.git julia-dev`

This sets up a remote named **origin** which tracks my github repo.

_Note that I am using the git protocol rather than the https protocol to clone my repository.  With github the git protocol runs over ssh and with proper setup, which is described in github documentation, I can push to my repository without having to enter a password._

```
julia-dev$ cd julia-dev
julia-dev$ git remote -v
origin	git@github.com:tgflynn/julia.git (fetch)
origin	git@github.com:tgflynn/julia.git (push)
```

# Keeping a local git repository in sync with upstream

I want my local **master** branch to always be in sync with the upstream **master** (or at least reasonably close, I certainly won't be updating it daily.)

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
