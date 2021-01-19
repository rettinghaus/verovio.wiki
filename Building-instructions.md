## Command-line tool

## OSX or Linux
                    
To build the command-line tool with CMake, run:
```
$ cd tools
$ cmake ../cmake
$ make
```
To install the executable and the resource files, run:
```
$ sudo make install
```
(If you do not install it and run it from a specific directory, you need to use the `-r` option to set the appropriate resource directory)

By default the executable is not stripped. To strip it during the installation do
```
$ sudo make install/strip
```
For seeing the command-line options, run:
```
$ ./verovio --help
```

For building it without Plain and Easy support (without <code>regex.h</code>), run:
```
$ cmake ../cmake -DNO_PAE_SUPPORT=ON
```

To allow PAE support again, you must run the command

```bash
$ cmake ../cmake -DNO_PAE_SUPPORT=OFF
```

since running `cmake ../cmake` will not clear the state of the define variable.

Likewise, the Humdrum importer can be turned on/off by using `NO_HUMDRUM_SUPPORT`. Also, to use the MusicXML Humdrum importer by default instead of the direct MusicXML importer, add `-DMUSICXML_DEFAULT_HUMDRUM=ON`.

For usage instructions, please check the following page on the verovio website: [Link](http://www.verovio.org/command-line.xhtml)

(Until version 2.6.0, the cmake command was `cmake .` and not `cmake ../cmake`)

#### Uninstall a previous version

To uninstall a previously installed version of Verovio from the system, run:
```bash
rm -f /usr/local/bin/verovio
rm -rf /usr/local/share/verovio
```

Occasionally there are problems with updates necessary to the `Makefile` when compiling a new version of verovio with make. It may be necessary to clear out the automatically generated cmake files and regenerate them. To do that, run:
```bash
rm -rf CMakeFiles CMakeCache.txt Makefile cmake_install.cmake
```

### Windows (10)

Install:

* [Microsoft C++ Build Tools] (https://visualstudio.microsoft.com/visual-cpp-build-tools)
* [make] (https://sourceforge.net/projects/gnuwin32/)

Run the following commands from the _x86 Native Tools Command Prompt for VS_ (with administrator priveleges):

```
cd <sourceCode>/tools 
cmake ../cmake -G "NMake Makefiles"
nmake
nmake install
```
After the installation, add `<sourceCode>/tools` to the [PATH](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/) of your system.

When running the commands, the resource path should be provided explicitly: 
```
-r "C:/Program Files (x86)/Verovio/share/verovio"
```

## XCode

For OS X users, there is also an XCode project in the Verovio root directory. By default, humdrum support is turned off in XCode. To turn in on, remove the `NO_HUMDRUM_SUPPORT` preprocessor macro.

## Visual Studio

* Install [CMake](https://cmake.org)
* Go into the tools folder of Verovio
* Execute `cmake ../cmake -DNO_PAE_SUPPORT=ON` (add `-DCMAKE_GENERATOR_PLATFORM=x64` for a x64 solution)
* Use the resulting Verovio.sln with Visual Studio


## JavaScript toolkit

To build the JavaScript toolkit you need to have the <a href="http://www.emscripten.org" target="_blank">Emscripten</a> compiler installed on your machine. Then run:
```
$ cd emscripten
$ ./buildToolkit -H
```
The toolkit will be written to:
```
./emscripten/build/verovio-toolkit.js
```

Building without `-H` will include the Humdrum support, which increases the size of the toolkit by about one third. In that case, the output will be written to `verovio-toolkit-hum.js`.

If you are building with another option set than previously, or if you want to regenerate the makefiles, add the option `-M`.

## NPM

The latest stable version is available via [NPM](https://www.npmjs.com/package/verovio)

    $ npm install verovio
        
## Building the Python toolkit
To build the Python toolkit you need to have swig and swig-python installed on your machine (see <a href="http://swig.org" target="_blank">SWIG</a>) and the Python distutils package.  To install SWIG in OS X using [Homebrew](http://brew.sh), type the command `brew install swig`. Then, to build it in-place, run:
```
$ cd bindings/python
$ python setup.py build_ext --inplace
```

If you want to install it, run:
```
$ cd bindings/python
$ python setup.py build_ext
$ sudo python setup.py install
```

For building it without Plain and Easy support (without <code>regex.h</code>), run:
```
$ python setup.py build_ext --inplace --define NO_PAE_SUPPORT
```

### Building with CMake

The Python toolkit can be built with CMake, which can be significantly faster because of parallel processing. However, you need at least version 3.13 of CMake for this to work. The steps are:
```
$ cd bindings
$ cmake ../cmake -B python -DBUILD_AS_PYTHON=ON
$ cd python
$ make -j8
```

*Installation with CMake has not be tested yet*

## Building the Java toolkit
To build the Java toolkit you need to have swig and swig-java installed on your machine (see <a href="http://swig.org" target="_blank">SWIG</a>). Then, to build it, run:

```
$ cd bindings/java
$ mvn package
$ mvn package
```

Note the `mvn package` command needs to be run twice. You can test it with the MEI and PAE examples. For example – replace `X.X.X` with the appropriate version number:

```
$ cd example-mei
$ javac -cp .:../target/VerovioToolkit-X.X.X.jar main.java 
$ java -cp .:../target/VerovioToolkit-X.X.X.jar main
```

This should write an output.svg file in the current directory. The PAE example will write the SVG to the standard output.

See [this](https://github.com/rism-ch/verovio/issues/996) issue for SVG output problems on non US Ubuntu.

## CocoaPods

You can use [CocoaPods](http://cocoapods.org/) to install `Verovio` by adding it to your to your `Podfile`:

```ruby
platform :ios, '12.0'
use_frameworks!
target 'MyApp' do
	pod 'Verovio', :git => 'https://github.com/rism-ch/verovio.git', :branch => 'develop'
end
```

Then, run the following command:

```bash
$ pod install
```

To use Verovio in your iOS project import
```bash
#import <Verovio/Verovio-umbrella.h>
```

See [https://github.com/Noroxs/VerovioExample](https://github.com/Noroxs/VerovioExample) for an example how to use it. To build and run the example, you need to:

* Navigate in the Terminal to the cloned directory
* Execute pod update
* Open the VerovioExample.xcworkspace and NOT the VerovioExample.xcodeproj
* Build and Run on any simulator or device

