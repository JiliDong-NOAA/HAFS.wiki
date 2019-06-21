1. Just pull one file from remote repository:

   $ git fetch community (remote repo)

   $ git checkout community/develop (repo/branch) filename

***

2. git diff only show file names

   $ git diff --name-only

***

3. diff one file

   $ git diff mybranch master -- myfile.cs

or

   $ git diff mybranch..master -- myfile.cs

***

