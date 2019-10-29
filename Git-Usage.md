So my current setup is that I've made a fork of the JuliaLang julia git repository.  This is necessary in order to submit PR's and I also use it to maintain branches that contain some of my work that isn't yet ready to submit back to the upstream project.  

# Initial working wirectory setup

Generally I keep a local working copy of my fork which I create like this:

`$ git clone git@github.com:tgflynn/julia.git julia-dev`

This sets up a remote named **origin** which tracks my github repo.

```
$ cd julia-dev
$ git remote -v
origin	git@github.com:JuliaLang/julia.git (fetch)
origin	git@github.com:JuliaLang/julia.git (push)
```

# Keeping a local git repository in sync with upstream

I want my local **master** branch to always be in sync with the upstream **master** (or at least reasonably close, I certainly won't be updating it daily.)

To achieve this the first thing we need to do is setup a remote reference to the upstream repository.  
