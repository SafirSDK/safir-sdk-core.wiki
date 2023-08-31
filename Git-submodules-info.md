# Deprecated information! Since 7.0 we use conan instead of submodules

# Cloning
The Safir SDK Core git repository uses git submodules for its third party dependencies. To clone the repository along with all submodules you now have to do:
````
git clone --recursive <repo>
````

If you have an existing repository in which you need to download the submodules you can do

````
git submodule update --init
````

# Switching branches
Old branches do not have git submodules and newer ones may add more. Switching to and from branches that have different submodule versions sometimes cause errors. The simple solution is to run a "deinit" before checking out a different branch:

````
git submodule deinit
````
And then do an `update --init` after the switch.

# Syncing mirrors with upstream
We now have our own mirrors of the third party modules on GitHub. To update one of the mirrors you clone the mirror and then do:
````
git remote add upstream <upstream-repo>
````
Then you should be able to follow these instructions: https://help.github.com/articles/syncing-a-fork/