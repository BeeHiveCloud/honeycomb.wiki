Config
------

Linux

```sh
export NODE_GYP_DIR=~/.node-gyp
export LIBMYSQL_INCLUDE_DIR=/usr/local/include/mysql
export LIBMYSQL_LIBRARY=/usr/local/lib64/mysql
export LD_LIBRARY_PATH=$LIBMYSQL_LIBRARY:$LD_LIBRARY_PATH
```

Mac OS X

```sh
export NODE_GYP_DIR=~/.node-gyp
export LIBMYSQL_INCLUDE_DIR=/usr/local/mysql/include
export LIBMYSQL_LIBRARY=/usr/local/mysql/lib
export DYLD_LIBRARY_PATH=$LIBMYSQL_LIBRARY:$DYLD_LIBRARY_PATH
```

Build
-----
```sh
mkdir build
cd build
cmake ..
cmake --build .
```