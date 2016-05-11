#Buidling instructions

## Command-line tool
                    
To build the command-line tool with CMake, run:
```
$ cd tools
$ cmake .
$ make
$ sudo make install
```
For seeing the command-line options, run:
```
$ ./verovio --help
```

For building it without Plain and Easy support (without <code>regex.h</code>), run:
```
$ cmake . -DNO_PAE_SUPPORT=OFF
```

### XCode

For OS X users, there is also an XCode 4 project in the Verovio root directory.
