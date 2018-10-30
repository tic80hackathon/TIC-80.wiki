# 本家Wiki
https://github.com/nesbox/TIC-80/wiki

# Getting Started
masterは今 wasm　がぶっ壊れてるのでstableブランチを使います。masterはCMakeに移行中ですが、stableはまだのMakefile
```
$ git clone --recursive git@github.com:tic80hackathon/TIC-80.git
```

brewでいろいろ入れたけど、何が必要かわからなくなったので、試した人が追加してください

MacOSネイティブのBuild
```
make macosx
open bin/tic80.app
```
wasmのBuildにemscriptenが必要
emscriptenの準備
```
https://github.com/juj/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh
```
これでemccが使えるようになる
```

```

