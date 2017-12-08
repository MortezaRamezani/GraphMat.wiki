Welcome to the GraphMat wiki!

You need to install mpich, which needs newer version of autoconf, automake and libtool

`./configure --prefix=<dir>/opt/`

`make -j 4`

`make install`

use `hash -r` to update bash cash.

to compile mpich, there is a problem `autogen.sh` file with older version of bash (I guess) where it checks for existence of hwloc (one of submodules), you need to fix that if statement.

`./autogen.sh`

`./configure --prefix=<dir>/opt/`

`make -j 4`

`make install`