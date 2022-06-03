Once you have a client up and running, take the following actions to capture the state of the client environment. Once you have these working (local) branches you can switch between clients by switching your `pyr-setup` branch and your `pyr` branch.

## Stop the container(s)

```
docker compose down
```

## Create a branch from `main`

```
git checkout -b <client>
```

## Deinit submodules of pyr-gems
This is required to add the `pyr-gems` directory to your local branch. Many of the gems are pulled from github and reside inside the bundler directory as a submodule.

```
sudo rm -rf pyr-gems/bundler/gems/*/.git
```

## Change ownership of pyr-gems

```
sudo chown -R $(id -u):$(id -g) pyr-gems
```

## Add & commit "persistent" directories to your branch
You may want to create a bash alias for this command as you will be using it in your workflow. You should always run it before switching away from your working branch.

```
git add -f pyr-gems/ pyr-mongo/ pyr-mysql/ && git commit -m 'wip'
```


## IMPORTANT NOTE ABOUT SWITCHING BRANCHES
In order to preserve the state of these "persistent" directories when switching branches, it is imperative that you use the `-f` flag. This will destroy and local changes you have and checkout the branch in a clean state.

```
git checkout -f <branch-name>
```