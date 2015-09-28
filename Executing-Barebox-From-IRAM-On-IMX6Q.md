Open up a terminal and do the following:
```
$ git clone git@github.com:ndreys/zodiac-openocd.git
$ cd zodiac-openocd
$ git checkout imx6q
$ ./bootstrap
$ ./configure --enable-ftdi
$ make
$ cd ..
```

Then to run Barebox:
```
$ git clone git@github.com:ndreys/zodiac-barebox.git
$ cd zodiac-barebox
$ git checkout imx6-iram
$ scripts/zii-imx6q-sram.sh
```
