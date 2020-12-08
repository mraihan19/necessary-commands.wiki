###### First install dependencies: <br>
`sudo apt-get install build-essential checkinstall ` <br>
`sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev `

###### Then download using the following command:

`wget https://www.python.org/ftp/python/3.7.6/Python-3.7.6.tgz `

Where the version can be specific, the above FTP location contains lots of versions.

###### Then just simply Extract and install it with follwoing commands:

`tar -xvf Python-<version>.tgz`<br> 
`cd Python-<version>  ` <br>
`./configure ` <br>
`make ` <br>
`make test` <br>
`make install`

###### Steps from here are to enable other libraries in linux to access the shared python libraries.

`cd /usr/local/lib/` <br>
`cp libpython3.so /usr/lib64/` <br>
`cp libpython3.so /usr/lib` <br>
`cp libpython3.7m.so.1.0 /usr/lib64/` <br>
`cp libpython3.7m.so.1.0 /usr/lib/` <br>
`cd /usr/lib64` <br>
`ln -s libpython3.7m.so.1.0 libpython3.7m.so` <br>
`cd /usr/lib` <br>
`ln -s libpython3.7m.so.1.0 libpython3.7m.so`