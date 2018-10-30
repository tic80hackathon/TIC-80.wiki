# 本家Wiki
https://github.com/nesbox/TIC-80/wiki

# Getting Started
```
$ git clone --recursive git@github.com:tic80hackathon/TIC-80.git
```

brewでいろいろ入れたけど、何が必要かわからなくなったので、試した人が追加してください
とりあえずcmakeは必要
```
$ brew install cmake
```
そしてMacOSネイティブのBuild
```
$ cmake CMakeLists.txt
$ make
$ open bin/tic80.app
```
