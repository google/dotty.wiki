# Introduction

The EFILTER source code build using [Python distutils](http://docs.python.org/distutils/), which support building a MSI and RPM.

Or directly packaged with different package managers:

* Using Debian package tools (DEB)
* Using Mac OS X package tools (PKG)

# Dependencies

EFILTER depends on various other projects to provide format support. These currently are:

* Python 2.7
* [six](https://pypi.python.org/pypi/six/)
* python-dateutil
* pytz

# Building

EFILTER uses [Python distutils](http://docs.python.org/distutils/).

You can obtain EFILTER by checking the source out of git repository:
```
git clone https://github.com/google/gotty.git
```

If you're running git on Windows make sure you have autocrlf turned off otherwise the tests using the test text files will fail.
```
git config --global core.autocrlf false
```

To build EFILTER run:
```
python setup.py build
```

To install run:
```
sudo python setup.py install
```

On Windows sudo is not available so run the command without it but make sure you can write to the Python site-packages (or equivalent) directory. On Windows it might be easier to build and install a MSI package.

## Building a distributable source package

To build a distributable source package run:
```
python setup.py sdist
```

This will create a tar.gz file in the dist sub directory, e.g.
```
dist/efilter-1458243536.tar.gz
```

## Building a MSI package

To build a msi package run:
```
python setup.py bdist_msi
```

This will create a msi file in the dist sub directory, e.g.
```
dist\efilter-1458243536.1.win32-py2.7.msi
```

## Building a RPM package

To build a rpm package run:
```
python setup.py bdist_rpm
```

This will create a rpm file in the dist sub directory, e.g.
```
dist/python-efilter-1455619628-1.noarch.rpm
```

To install run:
```
sudo rpm -ivh dist/python-efilter-1455619628-1.noarch.rpm
```

# Using Debian package tools (DEB)

Distutils has no build-in support for building dpkg (deb) packages.

To build a dpkg package run:
```
cd efilter
cp -rf config/dpkg/ debian
dpkg-buildpackage -rfakeroot
cd ..
```

This will create a deb file in the current directory, e.g.
```
python-efilter_1455619628-1_all.deb
```

To install run:
```
sudo dpkg -i python-efilter_1455619628-1_all.deb
```

# Using Mac OS X package tools (PKG)

pkgbuild can be used to create a Mac OS X package.

The following instructions show how to build efilter.pkg and efilter.dmg from the command line.

First build efilter:
```
/usr/bin/python setup.py build
```

Next install the build files
```
/usr/bin/python setup.py install --root $PWD/tmp
```

If you are planning to distribute efilter.pkg make sure it contains a copy of the APL license:
```
find $PWD/tmp -type d -name \*.egg-info -exec cp LICENSE {} \;
```

To create the package (directory):
```
pkgbuild --root $PWD/tmp --identifier com.github.google.dotty --version <version> --ownership recommended ../efilter-<version>.pkg
```

To create a distributable disk image:
```
hdiutil create ../efilter-<version>.dmg -srcfolder ../efilter-<version>.pkg -fs HFS+
```