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
SSL_PREFIX="/usr/local/opt/openssl@1.0" ./configure LDFLAGS=-L"${SSL_PREFIX}/lib" CPPFLAGS=-I"${SSL_PREFIX}/include" PKG_CONFIG_PATH="${SSL_PREFIX}/lib/pkgconfig" --disable-gui-tests --disable-tests --disable-bench --no-recursion
make
make deploy
```
![20220531_024849](https://user-images.githubusercontent.com/717118/171072290-c8198684-697d-4821-b059-0e682b5bc948.png)
![20220531_024857](https://user-images.githubusercontent.com/717118/171072313-dc19a3db-8bcd-472f-b7ac-8b3fd9e4cc13.png)
![20220531_024912](https://user-images.githubusercontent.com/717118/171072323-c7e307f8-2d1c-42eb-b39b-bba1cc169cdc.png)