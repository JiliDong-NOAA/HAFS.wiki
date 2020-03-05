### 1 Obtain the HAFS package (community version):

```
% git clone https://github.com/hafs-community/HAFS.git
$ cd HAFS
$ git checkout develop
$ git submodule update --init --recursive
```
### 2 Create a new feature branch from support/HAFS and work on it

Find out the submodule(s) the user would like to work on; please refer to Hierarchical Repository Structure

Now use FV3 (fv3atm) as an example:

``` 
$ cd HAFS/sorc/hafs_forecast.fd/FV3
$ git checkout support/HAFS
$ git pull origin support/HAFS
$ git checkout -b feature/change_sth
```
Work on this new branch by modifying/adding code

### 3 Push the changes

When ready to push the update/bug-fix/changes, first sync with the support/HAFS branch:

``` 
$ git checkout support/HAFS
$ git pull origin support/HAFS
$ git checkout feature/change_sth
$ git merge support/HAFS
``` 
Now commit and push the changes


