何にもわからず右往左往してた備忘録です。

## Overview

Drogonという、c++のフロントフレームワークを使用してサイトを表示。
ブラウザからMQTT通信をしたい。

ブラウザからMQTT投げる場合は、いきなりTCPソケットを張ることはできないので、MQTT over WebSocket を使うのが一般的、だそう。

なので、この方針でいこうと思う。（速いかは知らない。）

基本的には [Drogonの公式Wiki](https://github.com/drogonframework/drogon/wiki) をたどっていきます。

## Environment

- wsl: Ubuntu 22.04

