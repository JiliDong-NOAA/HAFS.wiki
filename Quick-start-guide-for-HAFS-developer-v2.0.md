### 1 Obtain the HAFS package (community version):

```
% git clone https://github.com/hafs-community/HAFS.git
$ cd HAFS
$ git checkout develop
$ git submodule update --init --recursive
```
### 2 Create a new feature branch from support/HAFS and work on it

```
Find out the submodule(s) the user would like to work on; please refer to Hierarchical Repository Structure

Now use FV3 (fv3atm) as an example:
 
$ cd HAFS/sorc/hafs_forecast.fd
$ git checkout support/HAFS
$ git pull origin support/HAFS
$ git checkout
```


    Fork the HAFS repository:

    Navigate to https://github.com/NOAA-EMC/HAFS, locate and click on the "fork" button towards the top right of the page.

    To get the personal fork (all branches included):

    $ git clone https://USER@github.com/USER/HAFS.git (remove --recursive here to avoid submodule/branch issue; recursive is done in submodule update)
