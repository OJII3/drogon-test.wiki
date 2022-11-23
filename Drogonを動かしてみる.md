# その１　静的なHTMLファイルを表示

はじめに、`main.cc` の `drogon::app().addListener("0.0.0.0",80);` を `drogon::app().addListener("0.0.0.0",3000);` に変更。

こうして開くポートを変えておかないと、ポート80は権限がないといわれてしまう。

それから `/build` に `index.html` を適当に作る。

そしてビルド。コマンドでもいいが、IDEでやってもいい。

そして実行。`localhost:3000/index.html`にブラウザでアクセスすると、`index.html`の中身が表示される。

それ以外のパスだと404ページが返される。成功。

# その２　サーバー側からレンダリング　①simple simple controller

コントローラーなるものを作成。自分で作ってもいいが、テンプレートを作ってくれるコマンドがある。

```shell
cd ../controller
drogon_ctl create controller TestCtrl
```

`TestCtrl.cc`と`TestCtrl.h`が作られる。コマンドから作ったっせいでIDEがうまく動いてくれなかった(泣)

`TestCtrl.h`を以下のように編集。

```c++
/**
 * @brief simple controller test
 */

#ifndef DROGON_MOSQUITTO_TESTCTRL_H
#define DROGON_MOSQUITTO_TESTCTRL_H

#include <drogon/HttpSimpleController.h>

using namespace drogon;

class TestCtrl : public drogon::HttpSimpleController<TestCtrl> {
public:
virtual void asyncHandleHttpRequest(const HttpRequestPtr &req,
std::function<void(const HttpResponsePtr &)> &&callback) override;
// &&はrValue reference ということらしい...?
PATH_LIST_BEGIN

PATH_ADD("/test", Get, Post);

PATH_LIST_END
};

#endif //DROTON_MOSQUITTO_TESTCTRL_H
```

`TestCtrl.cc`

```c++
#include "TestCtrl.h"

void
TestCtrl::asyncHandleHttpRequest(const HttpRequestPtr &req, std::function<void(const HttpResponsePtr &)> &&callback) {
    // write your application logic here
    auto res = HttpResponse::newHttpResponse();
    res->setStatusCode(k200OK);
    res->setContentTypeCode(drogon::CT_TEXT_HTML);
    res->setBody("Hello World");
    callback(res);
}
```

これで、ビルド（`make`）して実行します。`localhost:3000/test`にアクセスると、`Hello World`が無機質に表示されているのが確認できます。

# その３　サーバー側からレンダリング　②http controller

`/controller`以下に`User.h`, `User.cpp`を作成します。`drogon_ctl`で作成してくれるコマンドもありますが、IDEの関係上、手動で作成しました。

`User.h`を以下のように。
```c++
#pragma once

#ifndef DROGON_MOSQUITTO_USER_H
#define DROGON_MOSQUITTO_USER_H

#include <drogon/HttpController.h>

using namespace drogon;

namespace demo {

    class User : public drogon::HttpController<User> {
    public:
        METHOD_LIST_BEGIN
            METHOD_ADD(User::login, "/token?userId={1:userId}&password={2:password}", Post, Get);
        METHOD_LIST_END

        void login(const HttpRequestPtr &req,
                   std::function<void(const HttpResponsePtr &)> &&callback,
                   std::string &&userId,
                   const std::string &password);
    };

}

#endif //DROGON_MOSQUITTO_USER_H
```

`User.cpp`を以下のように。
```c++
/**
 * @brief login controller
 */

#include "User.h"

using namespace demo;

void User::login(const drogon::HttpRequestPtr &req, std::function<void(const HttpResponsePtr &)> &&callback,
std::string &&userId, const std::string &password) {
LOG_DEBUG << "User " << userId << " login";

auto res = HttpResponse::newHttpResponse();
res->setStatusCode(HttpStatusCode::k200OK);
res->setBody("userId: " + userId + ", password: " + password);
callback(res);
}
```

これで、`localhost:3000/demo/user/token?userId=hoge&password=foo`にアクセスすると、
ブラウザに`userId: hoge, password: foo`と表示されるようになりました。（とんだクソサイトｗ）

#　その４　サーバー側からレンダリング　③WebSocket

うーんWikiの通りに書いてみたけども...

`npm` の `wscat` とかいうやつで通信してみようとしたけどエラーつながっていない模様。理解が浅くて違うことやってるかもしれない。

とりあえずすっ飛ばす。必要があれば後で戻る。

## その５　view

`CSP`(`C++ Sever Pages`)というやつ。 拡張子は`.csp`。

phpみたいにhtmlにサーバー側の処理をかくような形式のやつっぽい(php未経験なので全然違うかも)。

