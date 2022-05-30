For those wanting to attempt a build here's the steps taken to get this version built on Monterey.

> The commands that follow assume you have installed every single package dependency from [/doc/build-osx.md](https://github.com/justinhartman/BARE-coin/blob/master/doc/build-osx.md)

## Clone this repo

As these changes are not in the upstream repo yet you will need to clone this one in order to get the changes to make this build possible.

```shell
git clone https://github.com/justinhartman/BARE-coin
```

## Remove Qt6 if you have it and install Qt5.

```bash
brew uninstall qt
brew install qt5
```

## Install openssl 1.0 as it is no longer supported

```shell
brew install rbenv/tap/openssl@1.0
```

## Install Berkley DB 4 from Homebrew

```shell
brew install berkeley-db@4
```

## Now you can configure and build...

```shell
BDB_PREFIX="/usr/local/opt/berkeley-db@4" SSL_PREFIX="/usr/local/opt/openssl@1.0" ./configure LDFLAGS=-L"${SSL_PREFIX}/lib" CPPFLAGS=-I"${SSL_PREFIX}/include" PKG_CONFIG_PATH="${SSL_PREFIX}/lib/pkgconfig" BDB_CFLAGS="${BDB_PREFIX}/include/" BDB_LIBS="${BDB_PREFIX}/lib/" --disable-gui-tests --disable-tests --disable-bench --no-recursion
make
make deploy
```