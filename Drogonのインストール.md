## Installation

必要なものを脳死でインストール。デフォで入ってるのも結構あった。

```shell
sudo apt install git
sudo apt install gcc
sudo apt install g++
sudo apt install cmake
```

```shell
sudo apt install postgresql-server-dev-all
sudo apt install libc-ares-dev
sudo apt install build-essential
sudo apt install doxygen
sudo apt install curl
```

```shell
sudo apt install libjsoncpp-dev
sudo apt install uuid-dev
sudo apt install openssl
sudo apt install libssl-dev
sudo apt install zlib1g-dev
```

その後、drogonをインストール。`sudo apt` じゃないんか...

```shell
cd $WORK_PATH
git clone https://github.com/drogonframework/drogon
cd drogon
git submodule update --init
mkdir build
cd build
cmake ..
make && sudo make install
```

プロジェクトを作成。

```shell
drogon_ctl create project drogon-mosquitto
```

これでひとまずおｋ。

そしてビルド。コマンドでもいいが、IDEでやってもいい。

そして実行。`localhost:3000/index.html`にブラウザでアクセスすると、`index.html`の中身が表示される。

それ以外のパスだと404ページが返される。成功。

