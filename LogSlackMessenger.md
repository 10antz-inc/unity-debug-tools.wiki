# LogSlackMessenger

![LogMsgMovie.gif](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/Movie/LogMsgMovie.gif?raw=true)

デバッグに必要な情報をSlackに送信することができます。

送信できる情報としましては、
- スクリーンショット
- 端末・システム・ユーザー情報
- デバッグログ

エラーだけ確認したいときはエラーログの出力のみ

全てのログを確認したい場合は全てのログをhtmlで出力します。

スクリーンショットがあることで、どのタイミングでエラーが発生したかを知ることができます。

## 初めに
LogSlackMessengerを利用するためには以下の３つの情報が必要になります
- Botユーザーのアクセストークン
- 送信先のチャンネルのチャンネルID
- 送信先のチャンネルのWebHookURL

Slackでワークスペースとチャンネルが作成されていることを前提として手順を説明していきます。

## Botユーザーを作成し、そのアクセストークンを取得する方法
 [Bot管理ページ](https://bigriverholdings.slack.com/apps/A0F7YS25R-bots)を開く
 
 ![スクリーンショット 2019-10-23 14.31.44.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/1.png?raw=true)
 
 Slackに追加ボタンを押し
 
 ![スクリーンショット 2019-10-23 14.32.41.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/2.png?raw=true)
 
 Botの名前を決め、ボットインテグレーションを追加する
 
 ![スクリーンショット 2019-10-23 14.33.56.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/3.png?raw=true)
 
 作成したBotのページのAPIトークンがアクセストークンとなる。

 次からはSlackでの操作
![スクリーンショット 2019-10-23 14.39.26.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/4.png?raw=true)

Botを追加したいチャンネルの設定でアプリを追加するを選択する。
![スクリーンショット 2019-10-23 14.28.13.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/5.png?raw=true)

先ほど作成したBotを追加

Unityに移動しAssets/LogSlackMessenger/Samples/Scenes/DebugLogSample.sceneを開く
HierarchyでLogSlackMessengerを選択し、InspectorのAccessTokenに先ほどのAPIトークンを入力する
![スクリーンショット 2019-10-23 14.36.18.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/6.png?raw=true)
先ほど作成したBotを追加する


## チャンネルIDを知る方法
Webブラウザで[Slack](https://slack.com/intl/ja-jp/signin)にアクセスする

指定のチャンネルを開く
その時にURLを確認すると以下のようになっている
https://app.slack.com/client/XXXXXXXXX/YYYYYYYYY
「/」で区切られた最後の文字列YYYYYYYYYがチャンネルidになっている

Unityに移動し、
Assets/LogSlackMessenger/Samples/Scenes/DebugLogSample.sceneを開く
HierarchyでLogSlackMessengerを選択し、InspectorのChannelIdに入力する


![スクリーンショット 2019-10-23 15.27.48.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/7.png?raw=true)

## WebHookURLを取得する

[こちら](https://bigriverholdings.slack.com/apps/new/A0F7XDUAZ--incoming-webhook-)からIncoming Webhookインテグレーションを追加する

![スクリーンショット 2019-10-23 15.30.37.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/8.png?raw=true)

追加すると以下の画面に遷移し、WebHookURLが取得できる
![スクリーンショット 2019-10-23 15.31.17.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/9.png?raw=true)

Unityに移動し、
Assets/LogSlackMessenger/Samples/Scenes/DebugLogSample.sceneを開く
HierarchyでLogSlackMessengerを選択し、InspectorのWebHookURLに入力する

![スクリーンショット 2019-10-23 15.35.22.png](https://github.com/10antz-inc/unity-debug-tools/blob/master/Docs/ScreenShot/LogSlackMessenger/10.png?raw=true)

UserNameは任意の名前を入力

## スクリーンショットを撮るときのプロジェクト独自の処理
Assets/LogSlackMessenger/Scripts/LogSlackMessenger.csにて

ScreenShotPreProcess() //スクリーンショットを撮る前に行う処理

void ScreenShotPostProcess() //スクリーンショットを撮った後に行う処理

が空の状態で定義されています。

ここでそれぞれのプロジェクトごとに、デバッグメニューを非表示にする処理を入れてスクリーンショットにデバッグメニューが映らないようにすることが可能です。

## その他送信したい情報があるとき
Assets/LogSlackMessenger/Scripts/LogSlackMessenger.cs
```
/// <summary>
/// ユーザー情報文字列を取得する
/// </summary>
string GetUserInfoString() {
    //***********************************************************************************************プロジェクトごとに定義//
    string ret = "";
    ret += string.Format("[Player ID,{0}]\n","[playerId]");
    ret += string.Format("[Version,{0}]\n","[version]");
    ret += string.Format("[API Server,{0}]\n","[api server]");

    return ret;
}
```
こちらで、それぞれのプロジェクトごとに送りたい情報を入力してください。